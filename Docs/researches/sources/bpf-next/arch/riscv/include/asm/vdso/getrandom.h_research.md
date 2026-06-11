# Research: sources/bpf-next/arch/riscv/include/asm/vdso/getrandom.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/vdso/getrandom.h`
Inline VDSO fallback syscall wrapper for `getrandom`. It issues `ecall` with `a0`/`a1`/`a2`/`a7` register assignments and returns the raw result. Integration role is user-space fallback path when no pure-VDSO implementation is possible.
