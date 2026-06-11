# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_assign_libbpf.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_assign_libbpf.c`
This is just `#define IPROUTE2_HAVE_LIBBPF` followed by inclusion of `test_sk_assign.c`. Its purpose is to instantiate the same logic under the libbpf-style map-definition path. Study the included file for behavior; this file’s role is configuration selection.
