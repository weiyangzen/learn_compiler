# Research: sources/bpf-next/arch/arm64/kernel/vdso32-wrap.S

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso32-wrap.S`
Purpose: embeds the built compat 32-bit vDSO image into kernel `.rodata` as `vdso32_start`/`vdso32_end`. Its integration role mirrors `vdso-wrap.S` for compat mappings in `vdso.c`. Dependency is the generated `arch/arm64/kernel/vdso32/vdso.so`. Risk is the same build/layout coupling as the 64-bit wrapper.
