# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_neigh.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_neigh.sh`
Purpose: validates that mirror-to-GRE updates correctly after the remote neighbor entry starts invalid and is later deleted/relearned; key logic is `ip neigh replace ... 00:11:22:33:44:55`, mirror install, expected failure, neighbor delete, then expected success; it depends on the standard GRE mirror topology and common helpers; integration role is neighbor-resolution lifecycle coverage.
