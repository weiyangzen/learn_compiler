# Research: sources/bpf-next/arch/riscv/kernel/vdso/vgettimeofday.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/vgettimeofday.c`
Simple wrappers mapping the VDSO ABI names `__vdso_clock_gettime`, `__vdso_gettimeofday`, and `__vdso_clock_getres` onto generic `__cvdso_*` implementations.

Integration role is symbol exposure. The file is intentionally thin.
