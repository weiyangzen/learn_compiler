# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_prio.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_prio.sh`
- Purpose: trivial variant of `sch_red_ets.sh` that reruns the same RED/ECN suite with a `prio` parent instead of `ets`.
- Key symbols/config: sets `QDISC=prio` and sources `sch_red_ets.sh`.
- Dependencies / study notes / risks: all substantive logic lives in the sourced file; this wrapper exists to reuse the same workload against a different parent scheduler shape.
