# Research: sources/bpf-next/lib/zstd/common/portability_macros.h

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/common/portability_macros.h`
- Purpose: pure-macro portability/configuration header shared by C and assembly code.
- Important symbols/configuration: fallback definitions for `__has_attribute`, `__has_builtin`, `__has_feature`; `ZSTD_HIDE_ASM_FUNCTION()` for ELF/Apple symbol visibility in assembly; `DYNAMIC_BMI2` runtime-dispatch enablement logic; `ZSTD_ASM_SUPPORTED` hardcoded to `1`; `ZSTD_ENABLE_ASM_X86_64_BMI2` hardcoded to `0`; optional CET hook `ZSTD_CET_ENDBRANCH`.
- Dependencies: only preprocessor/compiler environment, plus optional `<cet.h>` inclusion when available.
- Integration role: controls whether BMI2-specialized functions are compiled and whether assembly-specific paths can be referenced. `fse_decompress.c` and `huf_compress.c` rely on `DYNAMIC_BMI2`.
- Risks: comments describe richer detection than the current macro values actually enable; notably `ZSTD_ENABLE_ASM_X86_64_BMI2` is disabled outright here, so assembly paths are effectively suppressed regardless of other conditions. Because this file must stay macro-only, accidental C additions would break assembly inclusion.
- Study notes: the kernel-port version appears deliberately conservative about assembly even while permitting runtime BMI2 dispatch in C.
