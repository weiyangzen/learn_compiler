# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_vrf.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_vrf.sh`
Purpose: demonstrates and tests conntrack behavior with VRF double-hook processing, especially zone assignment and masquerade across VRF master vs lower device iterations. Important tests are `test_ct_zone_in`, `test_masquerade_vrf`, and `test_masquerade_veth`, using nft raw/nat chains plus `conntrack -L --zone`. Dependencies: VRF support, `nft`, `conntrack`, `socat`, namespaces. Risks/study notes: explicitly documents behavior changes around VRF conntrack reset semantics; assertions hinge on where hooks see `iif/oif`.
