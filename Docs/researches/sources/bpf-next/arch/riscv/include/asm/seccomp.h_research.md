# Research: sources/bpf-next/arch/riscv/include/asm/seccomp.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/seccomp.h`
Arch seccomp identity constants. It maps native audit arch, syscall count, and printable name to either riscv64 or riscv32 while reusing generic seccomp logic. Integration role is filter ABI tagging; very small but user-visible.
