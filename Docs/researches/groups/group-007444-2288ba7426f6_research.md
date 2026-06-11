## `sources/mold/third-party/zstd/lib/legacy/zstd_v05.c`
Purpose: single-file legacy decompressor implementation for Zstandard v0.5 frames, including its bundled low-level support layers (`mem`, `BITv05`, `FSEv05`, `HUFv05`), dictionary handling, block/frame parsing, and a buffered streaming wrapper (`ZBUFFv05_*`).

Important symbols/configuration:
- `ZSTDv05_DCtx` is the core decode state. It embeds FSE decode tables (`LLTable`, `OffTable`, `MLTable`), a Huffman table (`hufTableX4`), frame/header state, literal workspace, and dictionary/prefix continuity pointers.
- `ZSTDv05_HEAPMODE` controls whether `ZSTDv05_decompress()` allocates a heap context or uses a stack-local one.
- Constants define the wire format and decoder limits: `BLOCKSIZE` = 128 KB, `ZSTDv05_frameHeaderSize_min/max`, `ZSTDv05_blockHeaderSize`, `ZSTDv05_WINDOWLOG_ABSOLUTEMIN`, `ZSTDv05_DICT_MAGIC`, FSE/HUF table-log caps, literal/match/offcode bit widths.
- Public decode entry points funnel through:
  - `ZSTDv05_decompress()` -> `ZSTDv05_decompressDCtx()` -> `ZSTDv05_decompress_usingDict()`
  - streaming path via `ZSTDv05_decompressBegin*`, `ZSTDv05_nextSrcSizeToDecompress()`, `ZSTDv05_decompressContinue()`
  - buffered path via `ZBUFFv05_*`
- Entropy backends are implemented inline here:
  - `BITv05_*` backward bitstream reader
  - `FSEv05_*` table build and symbol decode
  - `HUFv05_*` Huffman table read and 1X/4X decode paths

Dependencies:
- Direct includes: [`zstd_v05.h`](sources/mold/third-party/zstd/lib/legacy/zstd_v05.h) and `../common/error_private.h`.
- Standard C library use is extensive: `malloc/free/calloc`, `memcpy/memmove/memset`, plus `stdio.h` for dormant debug code.
- Internal layers are compiled into this TU rather than separately linked, so binary behavior depends on these exact embedded legacy helpers.

Integration role:
- Provides mold’s compatibility path for decompressing old zstd v0.5 payloads and dictionaries without relying on a modern external zstd library.
- `ZSTDv05_findFrameSizeInfoLegacy()` supports frame-size/bound probing for legacy frames.
- `ZBUFFv05_*` wraps the strict chunked streaming decoder into a more conventional buffered incremental interface.

Risks:
- Legacy parser with dense pointer arithmetic and overlap-copy logic (`ZSTDv05_execSequence`, `ZSTDv05_wildcopy`); easy area for corruption bugs and hard-to-audit memory-safety edge cases.
- Some format cases are explicitly unsupported or stubbed: block-level `bt_rle` decompression returns `ERROR(GENERIC)`.
- Streaming decode requires exact chunk sizes from `ZSTDv05_nextSrcSizeToDecompress()`; callers that violate this contract fail immediately.
- Dictionary/static-table handling is fragile: `IS_PCH` literals require `flagStaticTables`, and malformed dictionary entropy tables map to `dictionary_corrupted`.
- 32-bit limitations are baked in (`windowLog > 25` rejected on 32-bit; many size/pointer assumptions depend on `MEM_32bits()` / `MEM_64bits()`).

Study notes:
- Read top-down by layer: memory helpers -> bitstream -> FSE -> HUF -> zstd frame/block decoder -> `ZBUFFv05`.
- For sequence decoding, the critical flow is `ZSTDv05_decodeSeqHeaders()` -> `ZSTDv05_decodeSequence()` -> `ZSTDv05_execSequence()`.
- For format understanding, `ZSTDv05_decodeLiteralsBlock()` and `ZSTDv05_getcBlockSize()` are the key block-header interpreters.

## `sources/mold/third-party/zstd/lib/legacy/zstd_v05.h`
Purpose: public C API for the embedded legacy Zstandard v0.5 decompressor, covering one-shot decode, dictionary decode, low-level streaming decode, and buffered streaming decode.

Important symbols/configuration:
- `ZSTDv05_MAGICNUMBER` identifies v0.5 frames.
- Opaque handles:
  - `ZSTDv05_DCtx` for direct decompression state
  - `ZBUFFv05_DCtx` for buffered streaming state
- Main APIs:
  - `ZSTDv05_decompress()`
  - `ZSTDv05_decompressDCtx()`
  - `ZSTDv05_decompress_usingDict()`
  - `ZSTDv05_findFrameSizeInfoLegacy()`
- Streaming APIs:
  - `ZSTDv05_getFrameParams()`
  - `ZSTDv05_decompressBegin_usingDict()`
  - `ZSTDv05_copyDCtx()`
  - `ZSTDv05_nextSrcSizeToDecompress()`
  - `ZSTDv05_decompressContinue()`
- `ZSTDv05_parameters` exposes frame/decode metadata; comments note `windowLog` is the practically useful field for decompression.
- `ZSTDv05_strategy` is declared for structural compatibility inside `ZSTDv05_parameters`, even though this file only exposes decompression APIs.

Dependencies:
- Includes `<stddef.h>` and `../common/mem.h` for `size_t`, `U32`, and `U64`.
- Error handling is API-visible through `ZSTDv05_isError()`, `ZSTDv05_getErrorName()`, `ZBUFFv05_isError()`, and `ZBUFFv05_getErrorName()`.

Integration role:
- Defines the compatibility boundary between mold and the vendored legacy zstd decoder implementation.
- Documents the strict contract that one-shot decompression requires the exact compressed size, while the low-level streaming API requires exact chunk sizes returned by `ZSTDv05_nextSrcSizeToDecompress()`.
- Buffered `ZBUFFv05_*` offers a safer adapter for callers that cannot naturally feed exact legacy frame fragments.

Risks:
- API semantics are stricter than modern “best effort” streaming interfaces; misuse of `compressedSize`, `srcSize`, or `dstCapacity` tends to hard-fail.
- `ZSTDv05_parameters` exposes many fields irrelevant to decode callers, which can mislead users into assuming broader support.
- Comments reveal legacy/documentation drift, e.g. a typo referencing `ZSTDv01_isError()` in `findFrameSizeInfoLegacy()` docs.

Study notes:
- This header is decompression-only despite carrying a compression-style strategy enum.
- If integrating at a high level, prefer `ZBUFFv05_*`; if integrating with an existing framed/chunked transport, use `ZSTDv05_nextSrcSizeToDecompress()` + `ZSTDv05_decompressContinue()`.
- The opaque-context API means ABI-sensitive code should not assume struct layout from the header; that layout exists only in the `.c` implementation.
