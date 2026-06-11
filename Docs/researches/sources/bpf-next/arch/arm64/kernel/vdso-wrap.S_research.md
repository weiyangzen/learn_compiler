# Research: sources/bpf-next/arch/arm64/kernel/vdso-wrap.S

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso-wrap.S`
Purpose: embeds the built 64-bit vDSO shared object into kernel `.rodata` as page-aligned `vdso_start`/`vdso_end` symbols. Dependencies are the generated `arch/arm64/kernel/vdso/vdso.so`, page-alignment macros, and the `emit_aarch64_feature_1_and` note emission. Integration role is purely as the byte source later mapped by `vdso.c`. Risk: build/layout coupling is absolute; a missing or malformed embedded blob breaks runtime vDSO setup.
