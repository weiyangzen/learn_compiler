# Research: sources/bpf-next/arch/arm64/kernel/vdso/vgettimeofday.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso/vgettimeofday.c`
Purpose: 64-bit vDSO ABI wrappers for time syscalls. The exported functions `__kernel_clock_gettime`, `__kernel_gettimeofday`, and `__kernel_clock_getres` simply forward to the common `__cvdso_*` helpers. Dependencies are those common helpers and the linker-script symbol export list. Study note: this file is thin ABI glue; semantics live elsewhere.
