# Research: sources/bpf-next/arch/arm64/include/asm/fpsimdmacros.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/fpsimdmacros.h`
Purpose: assembly macros for saving/restoring FPSIMD, SVE, and SME register state, including instruction encodings for old assemblers. Key symbols: `fpsimd_save/restore`, `_sve_*` and `_sme_*` encoding macros, `sve_load_vq`, `sme_load_vq`, `sve_save/load`, `sme_save_za/load_za`. Depends on assembler support helpers and sysreg conventions; integrates into low-level context-switch and exception assembly. Risks/study: this file hardcodes register-save layouts and fallback encodings, so it is central to ABI correctness for vector state.
