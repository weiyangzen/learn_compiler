# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_primitives.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_primitives.c`
Primitive-type CO-RE read test covering `char`, `int`, enum, pointer, and function-pointer fields. Important symbols are `core_reloc_primitives`, `core_reloc_primitives_enum`, and the `CORE_READ` helper. It integrates as baseline primitive relocation coverage; note that function pointers are only copied as values, not invoked.
