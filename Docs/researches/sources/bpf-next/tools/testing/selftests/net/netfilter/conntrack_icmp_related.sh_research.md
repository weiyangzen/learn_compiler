# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_icmp_related.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_icmp_related.sh`
Purpose: verifies that ICMP/ICMPv6 PMTU and redirect messages are classified as `RELATED`, including NAT-masqueraded ICMP echo flows. Important configuration is four-namespace routed topology with an MTU bottleneck, nft counters named `related`, `unknown`, `redir4`, `redir6`, and explicit NAT rules on `nsrouter1`. Dependencies: `nft`, namespaces, ping/ping6, sysctl forwarding. Risks/study notes: assertions are counter-value based and byte-count specific, so behavior is sensitive to packet formatting and kernel/accounting changes.
