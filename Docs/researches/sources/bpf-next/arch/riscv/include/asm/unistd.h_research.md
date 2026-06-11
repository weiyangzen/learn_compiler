# Research: sources/bpf-next/arch/riscv/include/asm/unistd.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/unistd.h`
Arch syscall-selection flags and syscall-count export. It requests specific compat/stat/secretmem behaviors before including uapi `unistd.h`, then defines `NR_syscalls`. Integration role is tiny but ABI-visible build plumbing.
