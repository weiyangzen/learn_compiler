# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-memory.json

Source group: `group-004529-26147fa07ce9`
Grouped report: `Docs/researches/groups/group-004529-26147fa07ce9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-memory.json`
This JSON is the Skylake-X `iMC` uncore PMU event catalog for memory-controller traffic, power state, queueing, and DRAM topology visibility. It is declarative input for `perf` event discovery rather than executable logic.

Important symbols/configuration:
- Common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit: "iMC"`, and `PerPkg: "1"`.
- User-facing aliases `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE` are derived from `UNC_M_CAS_COUNT.*` and add `ScaleUnit: "64Bytes"` for bandwidth-style interpretation.
- Fixed/reference events include `UNC_M_CLOCKTICKS` and fixed-counter `UNC_M_CLOCKTICKS_F`.
- A few entries define derived metrics inline via `MetricExpr`/`MetricName`, notably `power_channel_ppd` and `power_self_refresh`.
- Large event families cover DRAM activates/precharges/CAS counts, major modes (`READ`/`WRITE`/`PARTIAL`/`ISOCH`), RPQ/WPQ occupancy and inserts, power throttling, and exhaustive rank/bank/bank-group scoped `RD_CAS`/`WR_CAS` matrices.

Dependencies/integration role:
- Depends on the perf PMU-events JSON loader understanding Intel uncore event fields and exposing them for Skylake-X `iMC` devices.
- Integrates as the source of event names, descriptions, scaling, and formulas for `perf list/stat/record` on memory-controller PMUs.

Risks:
- Many events are flagged `Experimental`, so ABI/user-visible names may be less stable or less validated.
- The file is huge and repetitive; rank/bank matrices are easy to corrupt or desynchronize when editing.
- Interpretation risk is high: some events count cycles, some commands, some occupancy accumulations, and some are per-channel but marked `PerPkg`.
- Several closely related names differ only by mode/filter (`RD`, `RD_REG`, `RD_UNDERFILL`, `RD_RMM`, `RD_WMM`), so misuse can produce misleading analysis.

Study notes:
- Read this as a schema inventory grouped by subsystem: bandwidth (`CAS_COUNT`), page behavior (`ACT`/`PRE`), scheduler state (`MAJOR_MODES`, `PREEMPTION`), queue pressure (`RPQ`/`WPQ`), power/throttle, then topology-specific bank/rank probes.
- The `LLC_MISSES.*` aliases are notable because they convert low-level CAS commands into more approachable bandwidth counters.
