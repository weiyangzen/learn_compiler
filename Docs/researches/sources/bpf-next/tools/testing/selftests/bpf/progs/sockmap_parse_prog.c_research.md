# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sockmap_parse_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockmap_parse_prog.c`
Purpose: minimal `sk_skb` parser/verdict-path data access test. `bpf_prog1()` ensures at least 10 bytes via `bpf_skb_pull_data()`, writes `d[7] = 1`, and returns `skb->len`. Study note: the “pointless” write is intentional verifier and strparser coverage.
