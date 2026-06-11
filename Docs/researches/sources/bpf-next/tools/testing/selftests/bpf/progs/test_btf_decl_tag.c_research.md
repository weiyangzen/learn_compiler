# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_decl_tag.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_decl_tag.c`
BTF decl-tag generation test. It conditionally uses `__attribute__((btf_decl_tag))` on globals, struct fields/types, and function/parameter declarations, then touches a tagged map in `foo()`; the main study note is that the program itself is trivial, but the BTF emitted for declarations is the real artifact under test.
