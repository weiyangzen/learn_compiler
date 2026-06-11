# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_ints.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_ints.c`
Simple CO-RE primitive-integer coverage: reads signed and unsigned 8/16/32/64-bit fields from `data.in` into `data.out`. Important symbols are `core_reloc_ints` and repeated `CORE_READ()` calls. Its role is to confirm integer width/sign relocations remain stable; risk is low, but this is narrow and does not exercise padding or endianness transforms beyond raw field reads.
