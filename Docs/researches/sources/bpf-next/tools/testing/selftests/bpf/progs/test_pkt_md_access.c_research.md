# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_pkt_md_access.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_pkt_md_access.c`
Narrow-load access test for `struct __sk_buff` metadata fields (`len`, `protocol`, `hash`) under little- and big-endian layouts. The `TEST_FIELD` macro compares narrow loads to masked 32-bit loads. Integration-wise it validates verifier rewriting and field access semantics for skb metadata.
