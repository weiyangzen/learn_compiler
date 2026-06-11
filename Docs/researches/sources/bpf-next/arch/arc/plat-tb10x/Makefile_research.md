# Research: sources/bpf-next/arch/arc/plat-tb10x/Makefile

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/plat-tb10x/Makefile`
Purpose: build setup for TB10x platform support. Important details are the include path injection `-Iarch/arc/plat-tb10x/include` and `obj-y += tb10x.o`. Integration role: supplies platform-local headers and the machine-description object. Study note: the custom include path suggests this platform keeps private headers outside the generic ARC include tree.
