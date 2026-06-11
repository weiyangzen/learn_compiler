# Research: sources/bpf-next/arch/s390/include/asm/pgalloc.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/pgalloc.h`
Page-table allocation helpers for s390’s CRST/page-table hierarchy. It declares core alloc/free entry points, provides inline constructors for pgd/p4d/pud/pmd/pte levels with correct empty-entry initialization and ptdesc constructors, defines populate helpers using physical addresses, and exposes vmem/base-ASCE allocation utilities. Integration is with `mm_context` sizing (`asce_limit`), `pgtable.h` entry formats, and generic pagetable lifecycle; risk is level-folding awareness and matching alloc/free paths to the correct constructor/destructor.
