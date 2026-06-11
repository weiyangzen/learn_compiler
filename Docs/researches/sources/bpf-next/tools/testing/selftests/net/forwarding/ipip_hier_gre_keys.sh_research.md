# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_hier_gre_keys.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_hier_gre_keys.sh`
Purpose: hierarchical IPv4 GRE test using distinct ingress/egress keys; key config is the `111/222` ikey/okey pairing; dependencies are unchanged from the other `ipip_*` wrappers; risk is low in-file, with the main maintenance issue again being stale “without key” commentary.
