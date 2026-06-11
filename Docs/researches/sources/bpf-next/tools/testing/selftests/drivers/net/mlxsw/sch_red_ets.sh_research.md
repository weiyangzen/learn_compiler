# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_ets.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_ets.sh`
- Purpose: concrete RED/ECN test suite using an ETS or PRIO parent with two RED child qdiscs, one per VLAN-derived TC.
- Key symbols/config: `BACKLOG1=400000`, `BACKLOG2=1000000`; `install_root_qdisc`, `install_qdisc_tc0`, `install_qdisc_tc1`, and wrappers `ecn_test`, `ecn_test_perband`, `ecn_nodrop_test`, `red_test`, `mc_backlog_test`, `red_mirror_test`, `red_trap_test`, `ecn_mirror_test`.
- Dependencies / study notes / risks: sources `sch_red_core.sh`; `QDISC` defaults to `ets` but is overrideable. The backlog thresholds are intentionally separated so each TC’s RED configuration can be tested without cross-TC ambiguity.
