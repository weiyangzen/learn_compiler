# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_nfct.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_nfct.c`
Bridges IPVS and netfilter conntrack for NATed flows: it updates unconfirmed conntrack reply tuples (`ip_vs_update_conntrack`), confirms conntracks, creates expectations for related connections (`ip_vs_nfct_expect_related`), and tries to kill conntracks when IPVS connections terminate. Important integration points are `nf_conntrack_alter_reply`, expectation callback `ip_vs_nfct_expect_callback`, and tuple construction from IPVS connection fields; NAT-only guardrails skip non-masq and one-packet connections, and TCP applications may require sequence-adjust extension allocation. Dependencies are deep on nf_conntrack core/expect/seqadj/helper APIs and IPVS connection lookup helpers. Risks are subtle tuple-direction logic, NAT-only assumptions, and correctness for helper-driven related flows such as FTP; this file is central when debugging IPVS/NAT visibility in firewall hooks.
