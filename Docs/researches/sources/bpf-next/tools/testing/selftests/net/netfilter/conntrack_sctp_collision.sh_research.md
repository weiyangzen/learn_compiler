# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_sctp_collision.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_sctp_collision.sh`
Purpose: regression test for SCTP conntrack collision handling under delayed `INIT_ACK`/upcall timing. Important configuration is three-namespace routed topology, `tc netem delay` on SCTP `INIT_ACK`, router `iptables` dropping `INVALID,UNTRACKED`, and reduced `association_max_retrans` to force the issue sooner. Dependencies: `sctp_collision` helper, `tc`, `iptables`, SCTP kernel support. Risks/study notes: timing-sensitive, depends on precise SCTP behavior and artificial delay injection.
