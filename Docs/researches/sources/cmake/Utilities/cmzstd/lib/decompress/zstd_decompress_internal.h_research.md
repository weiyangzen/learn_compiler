# Research: sources/cmake/Utilities/cmzstd/lib/decompress/zstd_decompress_internal.h

## Purpose
This header is the shared internal state definition for zstd decompression. It centralizes constant lookup tables, sequence-symbol layouts, workspace sizing constants, decompression-stage enums, multi-dictionary support structures, literal-buffer metadata, and the full `ZSTD_DCtx` structure used across decompression source files.

## Important APIs/data structures
- Constant decode tables:
  - `LL_base`, `OF_base`, `OF_bits`, `ML_base`
  These map decoded FSE symbols to base lengths/offsets and extra-bit counts.
- Sequence symbol structures:
  - `ZSTD_seqSymbol_header`
  - `ZSTD_seqSymbol`
  - `SEQSYMBOL_TABLE_SIZE(log)` macro
- Workspace and entropy bundle:
  - `ZSTD_entropyDTables_t` groups LL/OF/ML FSE tables, Huffman table, repetition offsets, and temporary workspace.
- State enums:
  - `ZSTD_dStage`
  - `ZSTD_dStreamStage`
  - `ZSTD_dictUses_e`
  - `ZSTD_litLocation_e`
- Multi-dictionary support:
  - `ZSTD_DDictHashSet`
- `struct ZSTD_DCtx_s`:
  the decompressor’s complete mutable state, including entropy tables, checksum state, dictionary references, streaming buffers, output-history pointers, literal scratch space, and optional trace/fuzz fields.
- Shared internal function declarations:
  - `ZSTD_loadDEntropy()`
  - `ZSTD_checkContinuity()`
  - `ZSTD_DCtx_get_bmi2()`

## Control flow
- The header itself contains no decompression loop, but it defines the state machine vocabulary used by the implementation files.
- `ZSTD_dStage` models exact-input frame progression from header-size acquisition through checksum or skippable-frame skipping.
- `ZSTD_dStreamStage` models higher-level streaming orchestration: initialization, header loading, direct reads, staged loads, and flushes.
- `ZSTD_DCtx` fields are laid out to support these flows:
  - entropy pointers switch between default, dictionary, and rebuilt tables,
  - history pointers (`previousDstEnd`, `prefixStart`, `virtualStart`, `dictEnd`) let sequence execution resolve offsets across prefix and external dictionary segments,
  - buffer fields (`inBuff`, `outBuff`, `litBuffer`, `litExtraBuffer`) support streaming and split-literal cases,
  - parameter fields (`format`, `maxWindowSize`, `outBufferMode`, `refMultipleDDicts`, `maxBlockSizeParam`) influence setup and validation before decode.

## Dependencies
- `../common/mem.h` for low-level integer and byte types.
- `../common/zstd_internal.h` for zstd-wide constants such as `MaxLL`, `LLFSELog`, `ZSTD_REP_NUM`, block and window constants, and `HUF_DTable`.

## Integration points
- Included by `zstd_decompress.c` and `zstd_decompress_block.c`; it is the shared ABI between those translation units.
- `ZSTD_entropyDTables_t` is populated by dictionary loading in `zstd_decompress.c` and consumed during sequence/literal decode in `zstd_decompress_block.c`.
- `ZSTD_DDictHashSet` is managed in `zstd_decompress.c` to support `ZSTD_d_refMultipleDDicts`.
- Public `ZSTD_DCtx`/`ZSTD_DStream` APIs depend on this structure remaining consistent with `zstd.h`’s opaque type expectations.

## Risks
- This header encodes layout assumptions: comments note that the grouped FSE tables double as temporary workspace during dictionary creation, so reordering fields can break hidden invariants.
- `ZSTD_DCtx` is large and mode-rich. Adding fields without understanding reset paths or stream-stage expectations can create stale-state bugs.
- Buffer-size macros such as `ZSTD_LITBUFFEREXTRASIZE` and workspace-size macros are tightly coupled to wildcopy and Huffman/FSE helpers; changing them has broad correctness and performance implications.
- Conditional fields for legacy support, BMI2, fuzzing, and tracing mean build-configuration drift can expose structure-layout or initialization bugs.

## Test/build signals
- The file uses compile-time constants and helper macros instead of dynamic allocation for most entropy state, signaling that structure layout and stack/heap size behavior are intentional.
- Presence of `ZSTD_DCtx_get_bmi2()` and multiple feature-guarded fields shows the decompressor is expected to build under several CPU and instrumentation configurations.
- The declared shared helpers are narrow and explicit, which is a signal that cross-file coupling is deliberate and likely validated by the decompression implementation’s unit/fuzz tests.
