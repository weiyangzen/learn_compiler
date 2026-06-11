# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_hier_key.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_hier_key.sh`
Purpose: hierarchical IPv6 GRE test with a shared tunnel key; key config is `key 22` passed into both switch create helpers and reused traffic/MTU/remote-change probes; dependencies are `lib.sh` and `ip6gre_lib.sh`, with this file acting as a scenario specialization; study note: header comment still says “without key”, so documentation is stale relative to code.
