# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_hier.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_hier.sh`
Purpose: validates unkeyed IPv6 GRE over the “hierarchical” topology where overlay and underlay VRFs differ; important symbols are `sw{1,2}_hierarchical_create`, `gre_hier*` tests, and the remote-change cycle; it depends on `ip6gre_lib.sh` for all real mechanics and uses `lib.sh` for harness state; risk is mostly library-level because this file is only orchestration.
