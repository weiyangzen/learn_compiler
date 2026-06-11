# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_autocreate2.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_autocreate2.c`
Auto-create selection test with two optional `?struct_ops/test_1` programs (`foo`, `bar`) and one linked map choosing `bar`. The important integration detail is that link-time map initialization, not just section naming, determines which callback gets attached.
