# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_arrays.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_arrays.c`
CO-RE relocation test for arrays, nested arrays, and flexible-array-like members. `test_core_arrays()` reads selected elements into an output struct and also takes a CO-RE-relocated pointer to `in->a`; the main point is relocation of indices and substructure offsets.
