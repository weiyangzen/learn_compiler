# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/gre_multipath.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/gre_multipath.sh`
Weighted ECMP test where the route itself fans out across two GRE devices (`g1a`, `g1b`) instead of hashing inside a tunnel, with traffic balance inferred from VLAN ingress counters on the remote side. It is the simplest GRE multipath variant here and is useful for comparing direct tunnel nexthops against nexthop-object-based variants.
