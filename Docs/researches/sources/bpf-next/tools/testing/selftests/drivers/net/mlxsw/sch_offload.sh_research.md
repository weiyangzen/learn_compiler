# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_offload.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_offload.sh`
- Purpose: verifies qdisc offload indication combinations on a single device, including supported ETS/PRIO/RED/TBF/FIFO trees and unsupported layouts.
- Key symbols/config: helper constructors `with_ets`, `with_prio`, `with_red`, `with_tbf`, `with_pfifo`, `with_bfifo`, `with_drr`; recursive `with_qdiscs`; `check_all_offloaded` and `check_not_offloaded`; top-level tests `test_root`, `test_port_tbf`, `test_etsprio`, `test_etsprio_port_tbf`.
- Dependencies / study notes / risks: sources only `lib.sh`; logic parses `tc` JSON/stats plus plain `tc q sh ... invisible`. Supported-vs-unsupported expectations are encoded structurally, so this file is valuable for inferring the driver’s accepted qdisc composition model.
