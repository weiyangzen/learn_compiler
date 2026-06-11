## `sources/bpf-next/lib/lz4/lz4_compress.c`
Purpose: kernel-adapted LZ4 compressor, including one-shot compression, destination-size-limited compression, and streaming/dictionary continuation APIs.

Important symbols/configuration:
- `LZ4_compress_generic()` is the core encoder. Compile-time directives select table representation (`byPtr`/`byU32`/`byU16`), output limit policy, and dictionary mode (`noDict`, `withPrefix64k`, `usingExtDict`).
- Hash helpers (`LZ4_hash4`, `LZ4_hash5`, `LZ4_hashPosition`) and table accessors (`LZ4_putPosition*`, `LZ4_getPosition*`) implement the match finder.
- Exported APIs: `LZ4_compress_fast`, `LZ4_compress_default`, `LZ4_compress_destSize`, `LZ4_loadDict`, `LZ4_saveDict`, `LZ4_compress_fast_continue`, plus `LZ4_resetStream`.
- Size guards: `LZ4_MAX_INPUT_SIZE`, `LZ4_64Klimit`, `LZ4_COMPRESSBOUND()`, and acceleration fallback to `LZ4_ACCELERATION_DEFAULT`.

Dependencies:
- Relies on `lz4defs.h` for token constants, copy/count primitives, stream types, and enums.
- Uses kernel facilities from `linux/module.h`, `linux/kernel.h`, `linux/unaligned.h`.

Integration role:
- This is the normal-speed LZ4 encoder for kernel callers and streaming users. It maintains rolling hash/dictionary state in `LZ4_stream_t` work memory supplied by the caller.

Risks:
- Correctness depends on delicate pointer arithmetic around external dictionaries and prefix windows.
- `LZ4_compress_fast_continue()` always passes `limitedOutput`; callers must size `maxOutputSize` correctly or get `0`.
- Renormalization in `LZ4_renormDictT()` is essential to avoid 32-bit offset overflow in long-lived streams.

Study notes:
- Read `LZ4_compress_generic()` as: find match, backtrack for maximal prefix, emit literals, emit offset/match length, then seed next hashes.
- The `*_destSize*` path is not just a wrapper; it intentionally truncates how much source is consumed to fit a target output budget.

## `sources/bpf-next/lib/lz4/lz4_decompress.c`
Purpose: kernel-adapted LZ4 decoder covering safe, partial, fast, dictionary-based, and streaming decompression.

Important symbols/configuration:
- `LZ4_decompress_generic()` is the single inlined engine parameterized by end condition (`endOnInputSize` vs `endOnOutputSize`), partial/full decode, and dictionary mode.
- Public entry points include `LZ4_decompress_safe`, `LZ4_decompress_safe_partial`, `LZ4_decompress_fast`, `LZ4_decompress_*_continue`, and `*_usingDict`.
- Shortcut tables `inc32table` and `dec64table` optimize short-offset overlapping copies.
- Error convention: failures return a negative value derived from bytes consumed from input.

Dependencies:
- Uses `lz4defs.h` for token constants, copy helpers, `LZ4_STATIC_ASSERT`, and dictionary enums.
- Uses kernel headers for module export and unaligned access.

Integration role:
- Decodes blocks produced by both single-shot and streaming LZ4 encoders, including prefix and external-dictionary cases needed for rolling buffers.

Risks:
- `LZ4_decompress_fast()` trusts `originalSize` and does not validate input length; misuse is dangerous compared with the safe variants.
- The generic loop has many branch-dependent invariants around `LASTLITERALS`, wild copies, and ext-dict stitching; small edits can break parser restrictions.
- Streaming state (`prefixEnd`, `prefixSize`, `externalDict`) must match actual buffer layout.

Study notes:
- Separate the logic into phases: decode literal length, copy literals, read offset, decode match length, then resolve either prefix/ext-dict or in-block match copy.
- The “double dictionary” helpers are specifically for wrapped/ring-buffer streaming decode.

## `sources/bpf-next/lib/lz4/lz4defs.h`
Purpose: shared LZ4 kernel header defining architecture-aware primitives, constants, enums, and low-level helpers used by both compression and decompression.

Important symbols/configuration:
- Architecture/endianness switches: `LZ4_ARCH64`, `LZ4_LITTLE_ENDIAN`.
- Format constants: `MINMATCH`, `WILDCOPYLENGTH`, `LASTLITERALS`, `MFLIMIT`, `MATCH_SAFEGUARD_DISTANCE`, `ML_BITS`, `RUN_MASK`, `ML_MASK`.
- Memory helpers: `LZ4_read*`, `LZ4_write*`, `LZ4_copy8`, `LZ4_wildCopy`, `LZ4_count`.
- API control enums: `limitedOutput_directive`, `tableType_t`, `dict_directive`, `dictIssue_directive`, `endCondition_directive`, `earlyEnd_directive`.

Dependencies:
- Pulls in `linux/lz4.h` for public types/constants such as `LZ4_DISTANCE_MAX`, stream structs, and bounds macros.
- Uses kernel unaligned access, string ops, bitops, and types.

Integration role:
- Central ABI/implementation glue for the kernel LZ4 port. All source files depend on these definitions being consistent with `linux/lz4.h`.

Risks:
- `LZ4_wildCopy()` intentionally over-writes up to 7 bytes past `dstEnd`; callers must preserve the required guard space.
- `LZ4_count()` and `LZ4_NbCommonBytes()` rely on arch-specific word reads and bit-scan behavior.
- Any mismatch between these constants and external LZ4 format assumptions would break interoperability.

Study notes:
- This file is the best place to learn the encoding invariants before reading the larger state machines.
- The enums explain why the core functions are heavily parameterized instead of duplicated.

## `sources/bpf-next/lib/lz4/lz4hc_compress.c`
Purpose: high-compression LZ4 encoder for the kernel, with optimal parsing heuristics and streaming dictionary support.

Important symbols/configuration:
- `LZ4HC_CCtx_internal` state is initialized by `LZ4HC_init()` with `hashTable`, `chainTable`, base pointers, and limits.
- Match-finder core: `LZ4HC_Insert`, `LZ4HC_InsertAndFindBestMatch`, `LZ4HC_InsertAndGetWiderMatch`.
- Sequence emitter: `LZ4HC_encodeSequence()`.
- Main parser: `LZ4HC_compress_generic()` uses a multi-match search (`ml`, `ml2`, `ml3`) to prefer better future matches over greedy current ones.
- Exported streaming APIs: `LZ4_resetStreamHC`, `LZ4_loadDictHC`, `LZ4_compress_HC_continue`, `LZ4_saveDictHC`.

Dependencies:
- Shares `lz4defs.h` helpers/constants with normal LZ4.
- Requires `linux/lz4.h` types via `lz4defs.h`; uses kernel `memset`/module support.

Integration role:
- Provides a slower, higher-ratio alternative to `lz4_compress.c`, with the same general LZ4 block format and similar dictionary/streaming behavior.

Risks:
- Complex control flow around `_Search2`/`_Search3` is optimization-sensitive and easy to regress.
- Chain-table distance limiting and external-dictionary rebasing are correctness-critical for long streams.
- `LZ4_compress_HC_extStateHC()` requires aligned state memory; misaligned work memory returns `0`.

Study notes:
- Focus on the parsing strategy, not just the encoding format: this file’s main difference from normal LZ4 is better match selection, not a different block syntax.
- `OPTIMAL_ML` and `maxNbAttempts = 1 << (compressionLevel - 1)` are the main tuning levers.

## `sources/bpf-next/lib/lzo/Makefile`
Purpose: kernel build wiring for LZO compressor/decompressor objects.

Important symbols/configuration:
- `lzo_compress-objs := lzo1x_compress.o lzo1x_compress_safe.o`
- `lzo_decompress-objs := lzo1x_decompress_safe.o`
- Feature gates: `CONFIG_LZO_COMPRESS` and `CONFIG_LZO_DECOMPRESS`.

Dependencies:
- Standard kbuild composite-object mechanism; no code logic here.

Integration role:
- Builds separate compressor and decompressor modules/objects, with both safe and unsafe compression variants linked into `lzo_compress.o`.

Risks:
- The split implies symbol naming and macro-generated variants in the source must remain consistent with the objects listed here.

Study notes:
- Useful for understanding why `lzo1x_compress_safe.c` is just a macro wrapper around the main compressor source.

## `sources/bpf-next/lib/lzo/lzo1x_compress.c`
Purpose: kernel LZO1X compressor implementation, with both legacy and RLE-capable bitstream support generated through macros.

Important symbols/configuration:
- Macro scheme switches between unsafe and safe variants: `LZO_SAFE(name)`, `HAVE_OP`, `NEED_OP`, `LZO_UNSAFE`.
- Core worker: `lzo1x_1_do_compress()` scans for matches using a dictionary hash table in caller-provided `wrkmem`.
- Wrapper: `lzogeneric1x_1_compress()` chunks input, resets dictionary per chunk, emits version header (`17`, then `bitstream_version`) for versioned streams, and writes end marker.
- Exported APIs: `lzo1x_1_compress()` for v0, `lzorle1x_1_compress()` for RLE-enabled v1.

Dependencies:
- Uses `linux/lzo.h` constants/error codes and `lzodefs.h` match markers, offset limits, copy helpers, and `LZO_VERSION`.
- Uses unaligned access heavily for hash and match probing.

Integration role:
- Main LZO encoder used by kernel callers; source is designed to be reused verbatim by the safe wrapper translation unit.

Risks:
- Heavy macro indirection makes control flow and symbol names easy to misread.
- RLE zero-run special handling is only active when `bitstream_version` is nonzero; compatibility depends on matching decoder behavior.
- Unsafe variant assumes output buffer sufficiency via `HAVE_OP(x) == 1`.

Study notes:
- First understand the literal/match opcode emission cases (`M2`, `M3`, `M4`) from `lzodefs.h`, then trace how this file chooses among them by `m_len` and `m_off`.
- The chunking loop bounds work to `m4_max_offset + 1`, resetting the dictionary each chunk.

## `sources/bpf-next/lib/lzo/lzo1x_compress_safe.c`
Purpose: generates the bounds-checked LZO compressor variant by recompiling `lzo1x_compress.c` under different macros.

Important symbols/configuration:
- `#define LZO_SAFE(name) name##_safe` renames exported/internal functions.
- `#define HAVE_OP(x) ((size_t)(op_end - op) >= (size_t)(x))` activates actual output-capacity checks.

Dependencies:
- Includes `lzo1x_compress.c` directly; behavior is entirely driven by macro substitution.

Integration role:
- Produces `*_safe` compressor functions linked into `lzo_compress.o` per the Makefile.

Risks:
- This inclusion pattern means edits to `lzo1x_compress.c` affect both safe and unsafe variants; macro assumptions must stay compatible.
- Debugging can be confusing because source locations map to the shared implementation, not a separate file.

Study notes:
- Treat this file as build-time metaprogramming, not independent logic.

## `sources/bpf-next/lib/lzo/lzo1x_decompress_safe.c`
Purpose: bounds-checked LZO1X decoder for the kernel, including support for the newer RLE/zero-run bitstream extension.

Important symbols/configuration:
- Guard macros: `HAVE_IP`, `HAVE_OP`, `NEED_IP`, `NEED_OP`, `TEST_LB`.
- `MAX_255_COUNT` prevents integer overflow while decoding extended length fields with repeated zero bytes.
- Main API: `lzo1x_decompress_safe()`, returning `LZO_E_*` status codes and updating `*out_len`.
- Detects versioned streams with leading `17` + version byte, then supports a zero-run opcode path when `bitstream_version` is set.

Dependencies:
- Uses `linux/lzo.h` for error codes and public API contracts, `lzodefs.h` for opcode constants and copy helpers.
- Conditional `EXPORT_SYMBOL_GPL`/module metadata when not built `STATIC`.

Integration role:
- Sole decompressor object in the Makefile; handles both classic and RLE-enabled streams safely.

Risks:
- Decoder correctness relies on precise state transitions (`state`, `next`) and lookbehind validation.
- Several length-extension loops must avoid overflow and input overrun; this file explicitly hardens those cases.
- The end-of-stream condition is encoded as a special match (`m_pos == op` after `M4` path), which is format-specific and non-obvious.

Study notes:
- Read it as a bytecode interpreter: opcode class from `t`, then derive match distance/length, perform copy, and optionally append trailing literals via `match_next`.
- The RLE zero-run path is embedded in the `t < 32`/`M4` branch rather than being a separate top-level mode.

## `sources/bpf-next/lib/lzo/lzodefs.h`
Purpose: shared LZO kernel header defining copy primitives, architecture feature toggles, and LZO1X format constants.

Important symbols/configuration:
- `LZO_VERSION` distinguishes original format (`0`) from RLE-capable format (`1`).
- Copy helpers: `COPY4`, `COPY8`, with 64-bit fast path on `CONFIG_X86_64`/`CONFIG_ARM64`.
- Arch feature macros: `LZO_USE_CTZ64`, `LZO_USE_CTZ32`, `LZO_FAST_64BIT_MEMORY_ACCESS`.
- Format constants: marker classes `M1..M4`, min/max lengths and offsets, `MIN_ZERO_RUN_LENGTH`, `MAX_ZERO_RUN_LENGTH`.
- Dictionary configuration: `lzo_dict_t`, `D_BITS`, `D_SIZE`, `D_MASK`.

Dependencies:
- Assumes kernel config/endian macros and unaligned access helpers from including C files.

Integration role:
- Central contract between compressor and decompressor for opcode encoding, zero-run extension, and architecture-specific fast paths.

Risks:
- Offset/marker constants are wire-format-defining; changing them would break compatibility.
- Architecture macros alter emitted code paths and match-length scan strategy, so portability bugs can hide behind config differences.

Study notes:
- This header is the map for interpreting LZO opcodes in both encoder and decoder.
- The version/RLE constants explain the ambiguous-copy avoidance logic seen in the compressor and the zero-run decode path in the decompressor.
