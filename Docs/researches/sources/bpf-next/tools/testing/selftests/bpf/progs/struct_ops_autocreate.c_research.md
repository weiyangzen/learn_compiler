# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_autocreate.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_autocreate.c`
Exercises libbpf auto-creation and type matching for struct_ops maps. It defines valid and invalid struct layouts (`bpf_testmod_ops___v1`, `___v2`), mandatory vs optional sections (`.struct_ops.link`, `?.struct_ops`, `?.struct_ops.link`), and two `struct_ops/test_1` programs; the risk area is map/program autowiring when fields or targets do not match kernel-side ops.
