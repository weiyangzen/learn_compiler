# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1q_lag.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1q_lag.sh`
Purpose: GRE mirror test where the underlay egress is a team/LAG inside a VLAN-aware bridge, checking slave failover behavior; important symbols are `team_create lag loadbalance`, `test_lag_slave()`, ARP priming via `$ARPING`, and trap filters on `h3/h4`; it depends on `teamd`, `mirror_lib.sh`, and `mirror_gre_lib.sh`; study note: it models connectivity loss by administratively dropping slaves and expects mirrored traffic to follow the surviving path or stop entirely.
