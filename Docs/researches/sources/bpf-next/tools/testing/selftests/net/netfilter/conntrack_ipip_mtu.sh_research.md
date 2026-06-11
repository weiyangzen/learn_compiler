# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_ipip_mtu.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_ipip_mtu.sh`
Purpose: reproduces PMTU issues where conntrack-induced reassembly on an IPIP tunnel path can cause oversized packets to be dropped. Important flow is the detailed five-namespace topology, `test_path()` sending 1400-byte UDP payloads, then repeating after adding `iptables -A FORWARD -m conntrack --ctstate NEW`. Dependencies: `iptables`, `socat`, IPIP tunnel support, namespaces. Study note: the test compares bytes received before/after conntrack involvement rather than inspecting conntrack directly.
