# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_ets.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_ets.sh`
- Purpose: mlxsw-specific driver around a generic ETS selftest, exercising offloaded ETS scheduling in hardware datapath with additional buffer-threshold tuning.
- Key symbols/config: `ALL_TESTS`, `PARENT="parent 3:3"`, `switch_create`, `collect_stats`; adds a root `tbf` bottleneck on `$swp2`, calls `ets_switch_create`, then adjusts ingress/egress devlink pool thresholds per TC to keep all DWRR classes admitted.
- Dependencies / study notes / risks: sources `sch_ets_core.sh` and `devlink_lib.sh`; requires DCB/qdisc access via `bail_on_lldpad`. Counter collection waits for qdisc parent stats to advance before reading child `.bytes`, which is important for avoiding mid-update snapshots.
