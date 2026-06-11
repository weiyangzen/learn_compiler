# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/prot_sao.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/prot_sao.c`
Simple availability test for `PROT_SAO`: if the CPU is ISA 2.06, not ISA 3.1, and not a guest/LPAR by the chosen probe, it mmaps a 64K anonymous region with `PROT_SAO` and writes to it. Integration is minimal; the main limitation is that it only checks acceptance, not memory-ordering semantics.
