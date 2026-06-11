# Research: sources/bpf-next/tools/testing/selftests/drivers/net/team/propagation.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/team/propagation.sh`
Purpose: regression script for feature/flag propagation from team master to lowers during attach and flag changes. Important symbols: `team_lro()` uses `netdevsim` to trigger LRO propagation; `team_promisc()` exercises promiscuous propagation during `IFLA_MASTER`; `team_change_flags()` tests propagation via `ndo_change_rx_flags` and then adds a `macvlan` to check L2 address handling. Dependencies: `netdevsim`, `ethtool`, `ip`, sysfs add/remove device knobs, `udevadm`. Integration role: targeted crash/bug reproducer suite rather than general feature validation. Risks/study notes: no explicit assertions; failures show up as command errors or kernel issues.
