# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/bridge_brouter.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/bridge_brouter.sh`
Purpose: validates bridge “brouting” behavior where certain frames are routed instead of bridged using ebtables `BROUTING`. Important logic is `test_ebtables_broute()`, which toggles redirect/drop behavior, interface forwarding sysctls, and bridge `FORWARD` filtering to prove routing-vs-bridging paths. Dependencies: `ebtables`, `ip`, namespaces. Risks/study notes: tightly coupled to IPv4 ICMP only; failures are reported by connectivity expectations rather than inspecting tables/counters.
