# Research: sources/bpf-next/arch/parisc/include/asm/mman.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/mman.h`
PA-specific mmap policy hooks: reports MDWE unsupported and marks `MAP_STACK` regions `VM_GROWSUP` because PA userspace stacks grow upward. This is user-visible ABI behavior and easy to overlook when comparing to other Linux ports.
