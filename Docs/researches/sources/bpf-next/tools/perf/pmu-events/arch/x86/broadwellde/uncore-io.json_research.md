# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/uncore-io.json

Source group: `group-004469-217e0a3f2934`
Grouped report: `Docs/researches/groups/group-004469-217e0a3f2934_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/uncore-io.json`
- Purpose: declarative `perf` PMU event table for Broadwell-DE uncore I/O fabric, specifically unit `R2PCIe`. Each object exposes a named event alias plus hardware encoding fields such as `EventCode`, `UMask`, eligible `Counter`s, and package scope via `PerPkg`.
- Important symbols/configuration: event families cover clocking (`UNC_R2_CLOCKTICKS`), IIO credits (`UNC_R2_IIO_CREDIT.*`, `UNC_R2_IIO_CREDITS_*`), ring utilization on AD/AK/BL/IV paths with direction/polarity splits (`CW`, `CCW`, `EVEN`, `ODD`), ingress/egress queue occupancy and fullness (`RxR_*`, `TxR_*`), SBo credit acquisition/occupancy/stalls, and NACK/bounce diagnostics.
- Dependencies: depends on the perf PMU-events JSON schema and on Broadwell-DE hardware units/counter constraints. The `Unit` field is the routing key that binds these aliases to the R2PCIe PMU in perf.
- Integration role: this file is effectively the ABI between perf user-facing event names and the MSR/programming tuple used for uncore I/O monitoring. `PublicDescription` entries also encode intended metric composition, e.g. pairing occupancy accumulators with non-empty cycle counters to derive average occupancy/latency.
- Risks: several entries look copy-paste fragile. The final `UNC_R2_TxR_NACK_CW.*` block has mismatched brief text, event suffixes (`UP_*` vs `DN_*`), and `PublicDescription` strings, so consumers may get misleading help text even if encodings are correct. Counter availability is uneven (`0` only, `0,1`, or `0,1,2,3`), so naive tooling could over-request unsupported combinations.
- Study notes: the file is organized more by microarchitectural resource than by user scenario. For analysis, group it into ring traffic, credit pressure, ingress, and egress. Many events are ratios waiting to happen: occupancy/non-empty, acquired/used, and stall/full are the natural pairs.
