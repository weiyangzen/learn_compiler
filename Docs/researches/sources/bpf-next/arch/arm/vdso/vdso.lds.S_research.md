# Research: sources/bpf-next/arch/arm/vdso/vdso.lds.S

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/vdso/vdso.lds.S`
- Custom linker script for the ARM vDSO shared object: defines segment layout, discards writable sections, forces one executable `PT_LOAD`, and publishes versioned symbols such as `__vdso_clock_gettime` and `__vdso_gettimeofday`.
- Dependencies are architecture headers like `asm/vdso.h` and `vdso/datapage.h`. Main risks are ABI breakage from symbol/version changes and loader issues from segment/header layout changes.
