# Research: sources/bpf-next/arch/parisc/include/asm/Kbuild

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/Kbuild`
Header export/build metadata: marks `syscall_table_32.h` and `syscall_table_64.h` as generated and aliases several headers to generic implementations. Integration is with the exported-UAPI/generated-header pipeline; risk is mostly build-order correctness.
