# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/uncore-io.json

Source group: `group-004506-79f88b557c56`
Grouped report: `Docs/researches/groups/group-004506-79f88b557c56_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/uncore-io.json`
- Purpose: PMU event definitions for Knights Landing `M2PCIe` uncore I/O block, centered on ingress/egress queue pressure between PCIe-facing logic and CMS.
- Important symbols/config: `UNC_M2P_EGRESS_CYCLES_FULL.*`, `UNC_M2P_EGRESS_CYCLES_NE.*`, and `UNC_M2P_EGRESS_INSERTS.*` describe egress queue saturation/activity by message class and lane-like suffix (`AD_0`, `AK_1`, `BL_0`, `AK_CRD_1`). `UNC_M2P_INGRESS_CYCLES_NE.*` covers ingress non-empty cycles for `CBO_IDI`, `CBO_NCB`, `CBO_NCS`, and aggregate `ALL`.
- Dependencies: same perf pmu-events JSON schema as other files. `Unit` is always `M2PCIe`; `PerPkg` indicates socket/package scope. Some events allow only counters `0,1`, others `0-3`, so scheduling logic must respect per-event counter constraints.
- Integration role: this file complements the CHA-centric cache file by exposing PCIe-to-mesh queue occupancy and pressure, likely used when diagnosing I/O backpressure or CMS interaction from the I/O side.
- Risks: the naming is compact but easy to misread because `AD/AK/BL` and `_0/_1` are encoded only in the suffix. The prose has minor wording noise (“Counts the number of number of messages”), so automated documentation should prefer machine fields over descriptions.
- Study notes: the structure is small and regular. A good reading order is egress fullness, egress non-empty duration, egress inserts, then ingress non-empty sources; that gives a simple queueing model of I/O fabric behavior.
