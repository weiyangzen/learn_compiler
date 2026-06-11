# Research: sources/bpf-next/arch/parisc/include/asm/current.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/current.h`
Implements `current` by reading `cr30`. This is tiny but central low-level ABI: the kernel’s task pointer lives in that control register.
