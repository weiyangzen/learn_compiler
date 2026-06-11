# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_pkt_access.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_pkt_access.c`
Verifier/codegen test for ctx packet access across subprograms, including one writable packet access helper. Important symbols are `test_pkt_access_subprog1/2/3`, `get_skb_len()`, `get_skb_ifindex()`, `test_pkt_write_access_subprog()`, and the main TC parser. It integrates as a dense test of ctx argument typing, stack usage, packet bounds checks, and write access preservation across calls.
