# Research: sources/bpf-next/net/netfilter/xt_socket.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_socket.c`
- Purpose: `socket` match used by transparent proxy setups to detect whether a packet corresponds to a local socket, optionally requiring transparent sockets and optionally restoring socket marks.
- Key symbols: `socket_match()` for IPv4 and `socket_mt6_v1_v2_v3()` for IPv6 perform slow socket lookup when `skb->sk` is absent, reject wildcard listeners unless configured otherwise, and optionally copy `sk->sk_mark` into `skb->mark`.
- Dependencies/integration: relies on `nf_sk_lookup_slow_v4/v6`, defragmentation helpers `nf_defrag_ipv4_enable/disable` and `nf_defrag_ipv6_enable/disable`, and revision-specific flag validators.
- Risks/study notes: revisions mainly widen allowed flags. Defragmentation enable/disable is an important side effect of loading rules. IPv4 revision 0 has implicit default flags via a static local info struct.
