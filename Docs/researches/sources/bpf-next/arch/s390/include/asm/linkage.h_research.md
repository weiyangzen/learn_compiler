# Research: sources/bpf-next/arch/s390/include/asm/linkage.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/linkage.h`
Very small assembly-linkage helper that defines function alignment as `.balign CONFIG_FUNCTION_ALIGNMENT, 0x07`. The fill byte `0x07` matters for emitted padding in s390 text. Integration is with assembly files and compiler-generated alignment expectations.
