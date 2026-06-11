# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_size.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_size.c`
Size/offset introspection selftest for multiple field kinds using `bpf_core_field_size()` and `bpf_core_field_offset()`. Important symbols are `core_reloc_size`, `core_reloc_size_output`, and the mixed use of expression-based and type/member-based builtin forms. It integrates as ABI-shape metadata coverage; study array-element vs whole-array cases and note that it records metadata only, not actual reads.
