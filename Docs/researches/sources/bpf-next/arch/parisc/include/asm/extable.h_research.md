# Research: sources/bpf-next/arch/parisc/include/asm/extable.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/extable.h`
Defines the PA relative exception-table entry format with an extra `err_opcode` field, plus emitters for generic and `-EFAULT` fixups. It integrates with fault handling and user access helpers; risk is that fixup decoding depends on exact opcode/register conventions.
