# Research: sources/bpf-next/arch/arm64/kernel/vdso32/Makefile

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso32/Makefile`
Purpose: custom Kbuild recipe for the compat 32-bit vDSO. It selects `CC_COMPAT`/`LD_COMPAT`, rebuilds a self-contained set of CPP/C/ASM flags instead of reusing arm64 kernel flags, supports Thumb2 or ARM mode, links `vdso.so.raw`, munges it with the borrowed ARM `vdsomunge` host tool, and strips the final `vdso.so`. Dependencies include a working compat toolchain, `../../../arm/vdso/vdsomunge`, and the generated compat linker script. Risks: dual-toolchain drift is explicitly handled here, so unsupported flags or old compat compiler behavior are common failure surfaces.
