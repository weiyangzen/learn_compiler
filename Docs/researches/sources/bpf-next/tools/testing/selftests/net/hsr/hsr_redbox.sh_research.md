# Research: sources/bpf-next/tools/testing/selftests/net/hsr/hsr_redbox.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/hsr/hsr_redbox.sh`
Purpose: Validates HSR RedBox/interlink behavior connecting an HSR ring to SAN hosts through a bridge.

Important symbols/configuration: `setup_hsr_interfaces` builds namespaces `ns1`..`ns5`, with `ns1` as HSR node, `ns2` as RedBox HSR node with `interlink ns2eth3`, `ns3` as a bridge joining the interlink and two SAN links, and `ns4`/`ns5` as SAN endpoints. `do_complete_ping_test` checks connectivity between HSR nodes, between SANs, and across HSR-to-SAN boundaries, then reruns long pings after a fixed 5-second wait.

Dependencies: `hsr_common.sh`, `ip`, HSR support in iproute2 with `INTERLINK` support.

Integration role: Specialized topology test for RedBox bridging semantics rather than plain HSR ring behavior.

Risks: It hard-exits if `ip link help hsr` does not mention `INTERLINK`. There is no IPv6 path here; `ipv6=false` is fixed.

Study notes: This script tests mixed HSR/SAN forwarding through a bridge, not only redundancy inside the HSR fabric.
