# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/btf_type_tag.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_type_tag.c`
Small fixture for BTF type tags: conditionally defines `__tag1`/`__tag2`, a tagged pointer field in `struct btf_type_tag_test`, and a no-op fentry program `sub`. Role is presence/absence coverage for compiler-emitted BTF type-tag metadata.
