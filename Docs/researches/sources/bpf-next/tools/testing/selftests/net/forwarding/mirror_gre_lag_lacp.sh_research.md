# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_lag_lacp.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_lag_lacp.sh`
Purpose: GRE mirror test where both underlay ends use LACP teams rather than simple links, checking txability changes when team membership changes; important symbols are `team_create lag1/lag2 lacp`, `test_lag_slave()`, and recreation of H3’s team after each case; it depends on `teamd`, `mirror_lib.sh`, and basic `lib.sh` helpers; study note: comments call out mlxsw-style bottom-up constraints, which explains the tear-down/recreate sequence instead of reusing the same team device.
