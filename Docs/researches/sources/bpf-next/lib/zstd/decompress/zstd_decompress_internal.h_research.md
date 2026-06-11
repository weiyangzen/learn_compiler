# Research: sources/bpf-next/lib/zstd/decompress/zstd_decompress_internal.h

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/lib/zstd/decompress/zstd_decompress_internal.h`
- Purpose: shared internal decompression definitions: FSE base tables, workspace sizing, decoder context layout, and decompression-state enums.
- Important symbols: base/extra-bit arrays `LL_base`, `OF_base`, `OF_bits`, `ML_base`; `ZSTD_seqSymbol_header` and `ZSTD_seqSymbol`; `ZSTD_entropyDTables_t` holding LL/OF/ML FSE tables, HUF table, rep offsets, and workspace; `struct ZSTD_DCtx_s`, which carries entropy state, dictionary/window pointers, streaming buffers, literal scratch space, checksum state, and config flags like `ddictIsCold` and `disableHufAsm`.
- Configuration: `ZSTD_DECODER_INTERNAL_BUFFER` feeds `ZSTD_LITBUFFEREXTRASIZE`; `DYNAMIC_BMI2` optionally stores runtime CPU capability in `dctx->bmi2`; fuzz-only dictionary-tracing fields appear behind `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION`.
- Dependencies: depends on common zstd constants (`MaxLL`, `LLFSELog`, `HUF_DECOMPRESS_WORKSPACE_SIZE_U32`, `WILDCOPY_OVERLENGTH`, etc.) from upstream common headers.
- Integration role: this file defines the in-memory ABI that block/frame decompression code shares. Most fields touched in `zstd_decompress_block.c` originate here.
- Risks: `ZSTD_DCtx_s` is large and stateful; incorrect initialization or stale fields would cross-contaminate blocks, frames, and dictionaries. Workspace arrays are reused for different purposes, so size assumptions matter.
- Study notes: treat `ZSTD_DCtx_s` as the map of the decompressor. The key subareas are entropy tables, window continuity pointers, streaming buffers, and literal-buffer management fields.
