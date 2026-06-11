# Research: sources/bpf-next/arch/mips/include/uapi/asm/param.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/param.h`
- UAPI arch parameter header setting `EXEC_PAGESIZE` to `65536` and then including asm-generic parameters.
- Study note: `EXEC_PAGESIZE` can matter for loaders and legacy userland assumptions.
