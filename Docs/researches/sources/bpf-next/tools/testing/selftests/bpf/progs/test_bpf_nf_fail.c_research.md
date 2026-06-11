# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_bpf_nf_fail.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_bpf_nf_fail.c`
Negative conntrack-helper test suite. It covers illegal double insert, lookup-then-insert, writes to non-allowlisted `nf_conn` fields, wrong post-insert/post-alloc mutation sequences, and NULL trusted arguments for skb/xdp lookup helpers; the annotated failure messages capture verifier-side trusted-pointer rules.
