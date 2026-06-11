# Research: sources/bpf-next/arch/riscv/kernel/vdso/getcpu.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/getcpu.S`
VDSO `getcpu` wrapper. It simply performs an `ecall` to `__NR_getcpu` and returns.

There is no fast-path CPU-local computation here. Integration role is VDSO ABI presence rather than performance.
