# Research: sources/bpf-next/arch/riscv/include/asm/syscall_table.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/syscall_table.h`
Simple width-based include switch for generated syscall tables. It selects `syscall_table_64.h` or `_32.h` using `__BITS_PER_LONG`. Integration role is build-time table composition.
