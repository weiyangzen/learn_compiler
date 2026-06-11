# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_reverse_clash.c

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_reverse_clash.c`
Purpose: reproducer for reverse-direction UDP conntrack/NAT null-binding clashes where source port must remain unchanged. Important logic binds sockets to `127.0.0.11:56789` and `127.0.0.12:56790`, forks, cross-sends for `TEST_TIME`, and aborts via `die_port()` if peer port translation appears. Dependencies: UDP sockets, local loopback aliases, parent/child synchronization via repeated send/recv. Study note: pure reproducer binary; expected behavior depends on nft/iptables setup provided by the shell wrapper.
