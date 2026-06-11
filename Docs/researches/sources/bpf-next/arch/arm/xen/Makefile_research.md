# Research: sources/bpf-next/arch/arm/xen/Makefile

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/xen/Makefile`
- Builds ARM Xen guest support from `enlighten.o`, `hypercall.o`, `grant-table.o`, `p2m.o`, and `mm.o`.
- Integration role is architectural composition: these are the ARM-side guest runtime, hypercall ABI stubs, grant/p2m mapping pieces, and DMA handling.
