# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_hier_gre_key.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_hier_gre_key.sh`
Purpose: hierarchical IPv4 GRE test with a single GRE key; important config is `key 22` on both endpoints and reuse of common ping/MTU checks; it integrates through `ipip_lib.sh`; study note: its comment still says “without key”, which is documentation drift.
