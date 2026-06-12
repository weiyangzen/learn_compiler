# Chunk Research: chunk_5214c745d9c4_0001

Source path: `sources/valgrind/coregrind/m_debuginfo/zstddeclib.c`
Line range: 1-5935

## Scope and Role

This chunk is the opening portion of Valgrind's single-file Zstandard decompressor amalgamation. It covers the file/license prologue, Valgrind-specific dependency substitution, zstd portability/compiler/memory primitives, error handling, FSE and HUF public declarations, bitstream primitives, FSE normalized-count parsing, Huffman weight parsing, FSE decompression table construction and decode loops, CPU feature probing, and the beginning of the public/static `zstd.h` API declarations.

The chunk is not a complete decompressor. It establishes low-level infrastructure and declares the public decompression/compression-facing API, but the actual ZSTD frame/block decoder, dictionary objects, XXH checksum code, and most public function bodies are later in the file. The chunk ends at line 5935 immediately after the `ZSTD_compressSequences()` declaration and at the start of the documentation for `ZSTD_compressSequencesAndLiterals()`.

## Visible APIs and Entry Points

- Amalgamation/configuration entry points:
  - Bakes in `DEBUGLEVEL 0`, `MEM_MODULE`, `XXH_NAMESPACE ZSTD_`, `XXH_PRIVATE_API`, `XXH_INLINE_ALL`, `ZSTD_LEGACY_SUPPORT 0`, `ZSTD_STRIP_ERROR_STRINGS`, `ZSTD_TRACE 0`, and `ZSTD_DISABLE_ASM 1`.
  - Replaces standard memory routines with Valgrind core wrappers: `ZSTD_memcpy`, `ZSTD_memmove`, `ZSTD_memset`, and `ZSTD_free` map to `VG_(...)` APIs from `pub_core_basics.h`, `pub_core_mallocfree.h`, and `pub_core_libcbase.h`.
- Debug and error APIs:
  - `g_debuglevel`, `RAWLOG`, `DEBUGLOG`, `DEBUG_STATIC_ASSERT`, `ERR_isError`, `ERR_getErrorCode`, `ERR_getErrorName`, `ERR_getErrorString`, `RETURN_ERROR_IF`, `RETURN_ERROR`, `FORWARD_IF_ERROR`.
  - Public error helpers declared or defined here include `ZSTD_getErrorString`, `FSE_isError`, `FSE_getErrorName`, `HUF_isError`, and `HUF_getErrorName`.
- Memory/compiler primitives:
  - Type aliases `BYTE`, `U8`, `S8`, `U16`, `S16`, `U32`, `S32`, `U64`, `S64`.
  - Endian/unaligned I/O helpers `MEM_read*`, `MEM_write*`, `MEM_readLE*`, `MEM_writeLE*`, `MEM_readBE*`, `MEM_writeBE*`, `MEM_swap*`, `MEM_32bits`, `MEM_64bits`, `MEM_isLittleEndian`, `MEM_check`.
  - Compiler/portability helpers for inlining, target attributes, BMI2 dispatch, sanitizer annotations, prefetch, vectorization disablement, fallthrough, alignment, pointer-overflow-safe helpers, and maybe-null pointer addition.
- Bit and bitstream APIs:
  - Bit utilities `ZSTD_countTrailingZeros32`, `ZSTD_countLeadingZeros32`, `ZSTD_countTrailingZeros64`, `ZSTD_countLeadingZeros64`, `ZSTD_NbCommonBytes`, `ZSTD_highbit32`, and rotate-right helpers.
  - `BIT_CStream_t`/`BIT_DStream_t` and helpers `BIT_initCStream`, `BIT_addBits`, `BIT_addBitsFast`, `BIT_flushBits`, `BIT_flushBitsFast`, `BIT_closeCStream`, `BIT_initDStream`, `BIT_lookBits`, `BIT_lookBitsFast`, `BIT_skipBits`, `BIT_readBits`, `BIT_readBitsFast`, `BIT_reloadDStream`, `BIT_reloadDStreamFast`, and `BIT_endOfDStream`.
- FSE APIs and implementation:
  - Public declarations for `FSE_versionNumber`, `FSE_compressBound`, `FSE_readNCount`, `FSE_readNCount_bmi2`, `FSE_buildDTable_wksp`, and `FSE_decompress_wksp_bmi2`, plus many compression-side declarations retained by the upstream header.
  - Inline state APIs `FSE_initCState`, `FSE_initCState2`, `FSE_encodeSymbol`, `FSE_flushCState`, `FSE_initDState`, `FSE_peekSymbol`, `FSE_updateState`, `FSE_decodeSymbol`, `FSE_decodeSymbolFast`, and `FSE_endOfDState`.
  - Implemented decompression path includes `FSE_readNCount_body`, BMI2/default wrappers, `FSE_buildDTable_internal`, `FSE_decompress_usingDTable_generic`, and `FSE_decompress_wksp_body`.
- HUF APIs and partial implementation:
  - Header declarations for Huffman compression/decompression table sizes, `HUF_CElt`, `HUF_DTable`, repeat modes, flags, table readers, decoder selection, and 1X/4X decompression entry points.
  - Implemented here: `HUF_readStats`, `HUF_readStats_body`, default/BMI2 wrappers, and `HUF_readStats_wksp`.
- ZSTD public/static declarations:
  - Version/magic/block constants and public prototypes for one-shot compression/decompression, frame-size helpers, error helpers, contexts, streaming compression/decompression, dictionaries, dictionary IDs, prefix APIs, and memory-size queries.
  - Static-linking-only declarations begin here: frame header constants, parameter bounds, compression/frame parameter structs, dictionary/content enums, frame header APIs, decompression margin APIs, sequence structs, sequence bounds, sequence generation/merge, and `ZSTD_compressSequences()`.

## Control Flow

- Startup configuration is compile-time. The top of the file defines amalgamation flags before inlining upstream zstd modules. Those flags disable legacy and assembly paths, strip descriptive error strings, and route libc-like operations through Valgrind wrappers.
- Error propagation uses `size_t` sentinel values. `ERROR(name)` encodes `ZSTD_error_*` as a negative `size_t`; `ERR_isError()` identifies values above `ERROR(maxCode)`, and `CHECK_F`/`RETURN_ERROR_IF` short-circuit callers.
- Memory access flows through `MEM_*` helpers:
  - Compile-time selection prefers GCC's `aligned(1)` unaligned type trick when available, otherwise direct unaligned access or `ZSTD_memcpy`.
  - Higher-level little/big-endian readers conditionally byteswap based on `MEM_isLittleEndian()`.
- Bitstream compression writes forward into `BIT_CStream_t` by staging low bits in `bitContainer`, flushing whole bytes, then appending a 1-bit end marker in `BIT_closeCStream`.
- Bitstream decompression reads backward:
  - `BIT_initDStream()` seeds a register from the end of the source buffer and validates the end marker.
  - `BIT_readBits()` extracts bits from the current register and advances `bitsConsumed`.
  - `BIT_reloadDStream()` moves the source pointer backward, with distinct statuses for fully refilled, end-of-buffer, completed, and overflow.
- FSE normalized-count parsing:
  - `FSE_readNCount_body()` handles short headers by copying into an 8-byte local buffer and recursively using the normal parser.
  - It decodes tableLog, then iterates symbols, handling repeated zero runs, variable-width count codes, threshold updates, and consistency checks on `remaining`, `charnum`, and `bitCount`.
  - `FSE_readNCount_bmi2()` dispatches to BMI2-specialized code only when dynamic BMI2 support is enabled and requested.
- Huffman weight parsing:
  - `HUF_readStats_body()` accepts either a direct packed nibble header (`iSize >= 128`) or an FSE-compressed weight header.
  - It computes rank statistics, total weight, implied final symbol weight, tableLog, and tree validity constraints before returning consumed header bytes.
- FSE decompression:
  - `FSE_decompress_wksp_body()` reads normalized counts, validates `tableLog <= maxLog`, lays out the DTable inside caller-provided workspace, then calls `FSE_buildDTable_internal()`.
  - `FSE_buildDTable_internal()` initializes low-probability symbols, spreads symbols across the table with either a fast two-stage spread path or a high-threshold-aware path, then computes each decode cell's `nbBits` and `newState`.
  - `FSE_decompress_usingDTable_generic()` initializes two FSE states from the bitstream, decodes four symbols per main-loop iteration when possible, then finishes with a slower tail path.
- CPU feature flow:
  - `ZSTD_cpuid()` collects x86 CPUID feature registers using MSVC intrinsics or inline assembly variants, including special handling for PIC `ebx` preservation.
  - Macro-generated predicates such as `ZSTD_cpuid_bmi2()` expose feature tests to later dispatch code.
- API declaration flow:
  - `zstd.h` is inlined with `ZSTD_STATIC_LINKING_ONLY`, so both stable public API and experimental static-only API declarations are visible, even though many compression declarations are irrelevant or unimplemented in this decompressor-only build.

## State and Data Model

- Global state in this chunk is minimal:
  - `int g_debuglevel = DEBUGLEVEL` exists for debug logging but is effectively static release-mode state with `DEBUGLEVEL 0`.
  - `BIT_mask[]` is a static lookup table for masks up to 31 bits.
- Error state is represented entirely as encoded `size_t` return values and the `ZSTD_ErrorCode` enum. With `ZSTD_STRIP_ERROR_STRINGS`, `ERR_getErrorString()` always returns a stripped placeholder instead of per-code strings.
- Bitstream state:
  - `BIT_CStream_t` holds a write accumulator, bit position, start/current/end pointers.
  - `BIT_DStream_t` holds a read accumulator, consumed-bit count, current pointer, start pointer, and lower safe-load limit.
- FSE state:
  - Compression state (`FSE_CState_t`, `FSE_symbolCompressionTransform`) is declared/partially implemented because headers are shared, but this decompressor chunk primarily consumes decode state.
  - Decode state uses `FSE_DTableHeader` followed by a table of `FSE_decode_t { newState, symbol, nbBits }`.
  - `FSE_DState_t` stores the current state index and a pointer to the decode table.
  - `FSE_DecompressWksp` stores normalized counts before the DTable and secondary scratch area are overlaid in caller workspace.
- HUF state:
  - `HUF_CElt` is opaque and `HUF_DTable` is `U32`.
  - `HUF_readStats_body()` fills `huffWeight[]`, `rankStats[]`, `nbSymbolsPtr`, and `tableLogPtr`; actual DTable construction is declared but implemented later.
- ZSTD API state:
  - `ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_CDict`, and `ZSTD_DDict` are opaque in this chunk.
  - Streaming state is represented externally by `ZSTD_inBuffer` and `ZSTD_outBuffer` `{ pointer, size, pos }`.
  - Frame metadata uses `ZSTD_FrameHeader`, carrying content size, window size, block size, frame type, header size, dict ID, checksum flag, and reserved fields.
  - Experimental sequence state uses `ZSTD_Sequence` with literal length, match length, offset, and a currently mostly unused repcode field.

## Dependencies

- Valgrind core integration is visible at the top through `pub_core_basics.h`, `pub_core_mallocfree.h`, and `pub_core_libcbase.h`; these provide the `VG_(memcpy)`, `VG_(memmove)`, `VG_(memset)`, and `VG_(free)` hooks used instead of libc allocation/string APIs.
- Standard/compiler dependencies include `<stddef.h>`, `<stdint.h>` or fallback integer definitions, `<limits.h>`, selected intrinsics headers, CPUID inline assembly, sanitizer interface declarations, and compiler attributes.
- Upstream zstd modules inlined in this chunk include portions of `zstd_deps.h`, `debug.c/h`, `mem.h`, `compiler.h`, `portability_macros.h`, `error_private.h/c`, `zstd_errors.h`, `fse.h`, `huf.h`, `bits.h`, `bitstream.h`, `entropy_common.c`, `fse_decompress.c`, `zstd_common.c`, `cpu.h`, and `zstd.h`.
- Later chunks must supply implementations for most `ZSTD_*` public functions declared here, HUF DTable readers and decompressors, frame/block decompression logic, dictionaries, checksums, and any remaining common helpers.
- The visible decompression helpers depend heavily on internal macros and constants defined in the same chunk: `FSE_MAX_SYMBOL_VALUE`, `FSE_MAX_TABLELOG`, `FSE_TABLESTEP`, `HUF_TABLELOG_MAX`, `HUF_flags_bmi2`, `STREAM_ACCUMULATOR_MIN`, `DYNAMIC_BMI2`, `STATIC_BMI2`, and endian/memory helpers.

## Risks and Invariants

- The file is generated/amalgamated. Manual edits risk diverging from upstream zstd source and combine-script assumptions, especially around include-order-sensitive macros like `_GNU_SOURCE`, `MEM_MODULE`, `ZSTD_STATIC_LINKING_ONLY`, and `ZSTD_DISABLE_ASM`.
- Valgrind replaces memory functions but only `ZSTD_free` is defined in this range; allocation behavior and any absent `ZSTD_malloc` usage must be checked in later chunks.
- `MEM_FORCE_MEMORY_ACCESS==1` uses GCC `aligned(1)` typedefs for unaligned loads/stores. This is intentional for speed but nontrivial for strict-aliasing and portability analysis.
- Several helpers deliberately rely on pointer overflow or unsafe bit extraction and suppress sanitizer complaints. The decompressor's pointer arithmetic must preserve those invariants or UBSAN/ASAN behavior can change.
- Bitstream APIs have unsafe variants (`BIT_addBitsFast`, `BIT_readBitsFast`, `BIT_reloadDStreamFast`) with preconditions enforced mainly by asserts. Release builds can produce corrupted output or out-of-range state if callers violate those preconditions.
- `BIT_initDStream()` treats missing end markers as corruption/generic errors. Any caller that passes a non-exact bitstream size will fail or decode wrong symbols.
- `FSE_readNCount_body()` has dense bit manipulation and carefully avoids over-reading near `iend`. Off-by-one changes around `iend-7`, `iend-4`, `bitCount`, or zero-repeat handling are high risk.
- `FSE_buildDTable_internal()` overlays multiple scratch structures inside `workSpace`. Its workspace-size formulas, alignment assumptions, and `sizeof(FSE_DecompressWksp) % sizeof(FSE_DTable)` assertion are required for safe table placement.
- FSE fast mode is valid only when no symbol has probability above 50 percent. `FSE_buildDTable_internal()` clears `fastMode` for large normalized counts; using the fast decoder without this check is unsafe.
- `HUF_readStats_body()` requires the implied last weight to be a clean power-of-two remainder and requires rank-1 counts to be even and at least 2. These checks enforce a valid prefix tree.
- The CPUID inline assembly has platform-specific register preservation paths. Changes here can break PIC builds or clobber reserved registers on x86.
- Because `ZSTD_STRIP_ERROR_STRINGS` is enabled, diagnostics from `ZSTD_getErrorName()`/`ERR_getErrorString()` are intentionally low information. Debugging tooling should rely on error codes, not strings.
- Public zstd compression declarations are visible even though this file is named and configured as a decompressor amalgamation. Linkage expectations must be confirmed against later chunks before assuming all declared compression APIs are available.

## Unresolved Cross-Chunk References

- The chunk ends at line 5935 in the static-only API section just before the documentation and prototype for `ZSTD_compressSequencesAndLiterals()`. The rest of that declaration and subsequent experimental API declarations continue in the next chunk.
- Most stable `ZSTD_*` APIs declared here are not implemented in this range, including `ZSTD_decompress`, `ZSTD_getFrameContentSize`, `ZSTD_findFrameCompressedSize`, `ZSTD_createDCtx`, `ZSTD_freeDCtx`, `ZSTD_decompressDCtx`, streaming decompression, dictionary APIs, frame-header parsing, and decompression-margin helpers.
- Compression-side declarations (`ZSTD_compress*`, `ZSTD_CCtx*`, `ZSTD_CDict*`, sequence compression APIs, and advanced compression parameters) need later chunks to determine whether this decompressor amalgamation provides stubs, omitted implementations, or full code retained from upstream.
- HUF decode-table construction and data decompression are only declared here: `HUF_readDTableX1_wksp`, `HUF_readDTableX2_wksp`, `HUF_decompress1X*_wksp`, `HUF_decompress4X_*`, and `HUF_selectDecoder` require later chunks.
- ZSTD frame/block state machines, literal/sequence decoding, dictionary format parsing, repeat offsets, checksum handling, skippable frame handling, and memory context layout are outside this chunk.
- The XXH namespace is configured at the top, but actual xxHash implementation and checksum use are not visible in lines 1-5935.
- `ZSTD_cpuid()` predicates are defined here, but their consumers for BMI2/HUF/FSE/ZSTD dispatch appear later.
