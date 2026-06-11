# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_root.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_red_root.sh`
- Purpose: RED/ECN test suite for a single root RED qdisc instead of per-band child RED qdiscs.
- Key symbols/config: `BACKLOG=300000`; `install_qdisc` attaches `red` directly under `parent 1:`; exposes `ecn_test`, `ecn_test_perband`, `ecn_nodrop_test`, `red_test`, `mc_backlog_test`, `red_mirror_test`.
- Dependencies / study notes / risks: sources `sch_red_core.sh`; only VLAN/TC 10 is exercised because there is one root RED instance. This is the simplest reference when studying backlog/mark/drop helper behavior.
