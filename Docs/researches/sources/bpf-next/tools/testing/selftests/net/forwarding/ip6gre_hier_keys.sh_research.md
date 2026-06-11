# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_hier_keys.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_hier_keys.sh`
Purpose: hierarchical IPv6 GRE test for distinct ingress/egress keys; key symbols are mirrored `ikey 111` / `okey 222` assignments and the usual traffic/MTU/remote-change tests; it integrates by reusing `ip6gre_lib.sh` topology and verification helpers; risk is low in-file, but like the other keyed hierarchical script its top comment is outdated.
