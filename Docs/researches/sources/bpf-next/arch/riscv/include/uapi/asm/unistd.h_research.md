# Research: sources/bpf-next/arch/riscv/include/uapi/asm/unistd.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/uapi/asm/unistd.h`
Userspace width switch for syscall number headers. It includes `bitsperlong.h` and selects `unistd_64.h` or `_32.h`. Integration role is exported syscall-number ABI selection.
