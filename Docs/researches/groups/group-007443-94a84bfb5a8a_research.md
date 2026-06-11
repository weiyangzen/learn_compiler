## `sources/mold/third-party/zstd/lib/legacy/zstd_v03.c`
Purpose: single-file legacy decompressor for Zstandard v0.3 frames, with embedded low-level helpers for endian-safe memory access, backward bitstream decoding, FSE decoding, Huffman decoding, block parsing, one-shot decompression, frame-size probing, and a direct streaming API.

Important symbols/configuration:
- `ZSTD_magicNumber` is `0xFD2FB523`, binding this decoder to v0.3 frames only.
- Compile-time knobs include `ZSTD_MEMORY_USAGE`, `ZSTD_HEAPMODE`, `ZSTD_LEGACY_SUPPORT`, FSE/HUF table-log constants, `BLOCKSIZE`, and sequence coding limits like `LLbits`, `MLbits`, `Offbits`.
- Core state is `struct ZSTDv03_Dctx_s`, which stores FSE decode tables, block-stream phase, expected next input size, literal buffer, and prefix-history pointers.
- Public wrappers exported at bottom: `ZSTDv03_decompress`, `ZSTDv03_createDCtx`, `ZSTDv03_freeDCtx`, `ZSTDv03_resetDCtx`, `ZSTDv03_nextSrcSizeToDecompress`, `ZSTDv03_decompressContinue`, plus `ZSTDv03_findFrameSizeInfoLegacy`.

Dependencies and integration role:
- Includes `zstd_v03.h` plus shared zstd internals from `../common/compiler.h` and `../common/error_private.h`, but most algorithmic machinery is compiled inline inside this TU.
- Acts as a compatibility decoder for old compressed artifacts inside mold’s vendored zstd copy; callers only need the thin versioned API from `zstd_v03.h`.
- Uses internal error protocol via `ERROR(...)`, `ERR_isError`, `ERR_getErrorName`-style helpers embedded here.

Notable implementation flow:
- Frame parsing: `ZSTD_getcBlockSize` decodes 3-byte block headers and tags `bt_compressed`, `bt_raw`, `bt_rle`, `bt_end`.
- Literals: `ZSTD_decodeLiteralsBlock` handles compressed/HUF, raw, and RLE literal sub-blocks.
- Sequences: `ZSTD_decodeSeqHeaders`, `ZSTD_decodeSequence`, and `ZSTD_execSequence` rebuild literal/match streams using FSE-coded LL/ML/offset tables.
- Streaming mode is a simple 3-phase state machine over frame header, block header, and block content.

Risks:
- RLE blocks at the top-level block layer are explicitly unsupported and return `ERROR(GENERIC)`.
- Heavy pointer arithmetic and “wildcopy” over-copy semantics rely on carefully maintained guards; this is typical performance C but fragile for maintenance.
- `ZSTD_decodeSequence` and match-copy logic contain late corruption correction paths rather than hard fail-fast parsing.
- Visible API mismatch: header declares `ZSTDv03_decompressDCtx`, but this file does not export that exact symbol; only internal `ZSTD_decompressDCtx` exists and wrappers omit it.

Study notes:
- Read in layers: `MEM_*`/`BIT_*` first, then FSE/HUF table construction, then `ZSTD_decompressSequences`, then frame/block orchestration.
- This file is effectively a snapshot of early zstd internals, not a thin adapter around modern common code.

## `sources/mold/third-party/zstd/lib/legacy/zstd_v03.h`
Purpose: public C header for the v0.3 legacy decompressor API.

Important symbols/configuration:
- Declares one-shot decompression: `ZSTDv03_decompress`.
- Declares legacy frame inspection helper: `ZSTDv03_findFrameSizeInfoLegacy`.
- Declares error test: `ZSTDv03_isError`.
- Declares opaque streaming context type `ZSTDv03_Dctx` and direct streaming functions `ZSTDv03_resetDCtx`, `ZSTDv03_nextSrcSizeToDecompress`, `ZSTDv03_decompressContinue`.
- Version discriminator is `ZSTDv03_magicNumber 0xFD2FB523`.

Dependencies and integration role:
- Only depends on `<stddef.h>`.
- Serves as the stable integration boundary for code that must decode v0.3 frames without including the large internal legacy implementation.

Risks:
- Comment text says errors can be checked with `ZSTDv01_isError()`, which is inconsistent with the actual v0.3 API naming.
- Declares `ZSTDv03_decompressDCtx(void* ctx, ...)`; the provided `.c` file does not visibly export a matching public symbol, so consumers relying on that declaration may hit link failures depending on build wiring.

Study notes:
- The header is intentionally narrow; all ABI-relevant context layout remains opaque.
- When auditing callers, verify whether they use only the exported wrappers that are actually defined in `zstd_v03.c`.

## `sources/mold/third-party/zstd/lib/legacy/zstd_v04.c`
Purpose: single-file legacy decompressor for Zstandard v0.4 frames, extended beyond v0.3 with explicit frame-parameter parsing, dictionary-aware decompression, direct streaming, and buffered streaming (`ZBUFFv04_*`).

Important symbols/configuration:
- `ZSTD_MAGICNUMBER` is `0xFD2FB524`, identifying the v0.4 wire format.
- `ZSTD_parameters` carries parsed frame/window settings; `ZSTD_getFrameParams` reads them from the frame header.
- `struct ZSTDv04_Dctx_s` tracks FSE tables, continuity/dictionary bases (`base`, `vBase`, `dictEnd`), expected input size, header staging, literals, and streaming stage.
- Buffered streaming adds `struct ZBUFFv04_DCtx_s` with input/output ring-style buffers and state machine `ZBUFF_dStage`.
- `ZSTD_HEAPMODE` controls whether top-level `ZSTDv04_decompress` allocates a heap context or uses a stack context.

Dependencies and integration role:
- Includes `zstd_v04.h`, `../common/compiler.h`, `../common/error_private.h`, and `../common/debug.h`.
- Like v0.3, this TU embeds `MEM_*`, `BIT_*`, FSE, and HUF code rather than consuming them from separate compiled objects.
- Integrates into mold as a compatibility path for old zstd-compressed data, with both raw and buffered APIs available to callers.

Notable implementation flow:
- Header parsing is split into `ZSTD_decodeFrameHeader_Part1` and `_Part2`; v0.4 reads `windowLog` from byte 4 and rejects reserved high bits.
- `ZSTD_checkContinuity` and `ZSTD_decompress_insertDictionary` manage external dictionary / previous-output address rebasing through `base`, `vBase`, and `dictEnd`.
- `ZSTD_execSequence` handles matches that reference either current prefix or external dictionary, including cross-boundary copies.
- `ZBUFF_decompressContinue` is a staged buffered adapter over the direct streaming decoder, resizing buffers from parsed `windowLog`.

Risks:
- Top-level block-type `bt_rle` is still unsupported and returns `ERROR(GENERIC)`.
- Dictionary/prefix rebasing logic is subtle; wrong caller-side buffer continuity or dictionary lifetime would corrupt output.
- `ZBUFF` dynamically allocates both input and output buffers based on frame parameters; allocation failure is surfaced via `ERROR(memory_allocation)`.
- As in v0.3, performance-oriented copy logic (`ZSTD_wildcopy`, overlap-specialized match copy) depends on tight bounds reasoning.

Study notes:
- Compared with v0.3, the important conceptual additions are frame-parameter decoding, external dictionary support, and the buffered streaming wrapper.
- For review, focus on `ZSTD_getFrameParams`, `ZSTD_checkContinuity`, `ZSTD_execSequence`, and `ZBUFF_decompressContinue`; those are the main behavioral deltas.

## `sources/mold/third-party/zstd/lib/legacy/zstd_v04.h`
Purpose: public header for the v0.4 legacy decompression API, exposing one-shot, direct-streaming, and buffered-streaming entry points.

Important symbols/configuration:
- One-shot API: `ZSTDv04_decompress`, `ZSTDv04_decompressDCtx`, `ZSTDv04_isError`, `ZSTDv04_findFrameSizeInfoLegacy`.
- Direct streaming API uses opaque `ZSTDv04_Dctx` with `ZSTDv04_resetDCtx`, `ZSTDv04_nextSrcSizeToDecompress`, `ZSTDv04_decompressContinue`.
- Buffered streaming API uses opaque `ZBUFFv04_DCtx` with create/free/init, optional `ZBUFFv04_decompressWithDictionary`, `ZBUFFv04_decompressContinue`, error helpers, and recommended buffer-size helpers.
- Version discriminator is `ZSTDv04_magicNumber 0xFD2FB524`.

Dependencies and integration role:
- Only depends on `<stddef.h>`.
- This is the consumer-facing contract for legacy v0.4 decode paths; it hides all context layout and internal FSE/HUF machinery.

Risks:
- Comments still reference `ZSTDv01_isError()` in a few places, reflecting copy-forward legacy documentation rather than exact API naming.
- The direct and buffered streaming APIs require strict caller sequencing; misuse of `nextSrcSizeToDecompress`/`decompressContinue` or dictionary lifetime will break decoding.

Study notes:
- The header clearly shows that v0.4 is materially richer than v0.3: dictionary-aware buffered decompression is part of the public surface.
- ABI-wise, both `ZSTDv04_Dctx` and `ZBUFFv04_DCtx` are opaque, so compatibility depends on symbol presence rather than struct layout exposure.
