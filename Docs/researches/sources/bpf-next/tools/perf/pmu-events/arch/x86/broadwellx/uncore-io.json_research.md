# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-io.json

Source group: `group-004473-4d642af773f7`
Grouped report: `Docs/researches/groups/group-004473-4d642af773f7_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-io.json`
Purpose: declarative Broadwell-X uncore I/O PMU table for the `R2PCIe` unit. It maps perf event names to raw encodings for ring traffic, ingress/egress queues, IIO credits, SBo credits, stalls, and clockticks.

Important symbols/configuration: every record is schema-driven with `EventName`, `EventCode`, optional `UMask`, `Counter`, `Unit: "R2PCIe"`, and `PerPkg: "1"`. Repeated families show how the hardware is sliced:
`UNC_R2_RING_*_USED.*` for AD/AK/BL/IV rings and direction/polarity,
`UNC_R2_RxR_*` and `UNC_R2_TxR_*` for ingress/egress queue occupancy/full/not-empty,
`UNC_R2_IIO_CREDIT*` and `UNC_R2_IIO_CREDITS_*` for IIO credit state,
`UNC_R2_SBO0_*` and `UNC_R2_STALL_NO_SBO_CREDIT.*` for SBo credit pressure,
`UNC_R2_CLOCKTICKS` as a time base.

Dependencies/integration role: this file is data, not executable logic; it depends on perf’s pmu-events JSON schema and on the Broadwell-X uncore PMU naming/encoding conventions. `Counter` constraints are important operationally because some metrics are only valid on counters `0,1` or only `0`, which affects multiplexing and derived analyses.

Risks: there are visible naming/description inconsistencies in the `UNC_R2_TxR_NACK_CW.*` tail entries. Several `BriefDescription`/`PublicDescription` strings do not match the `EventName` suffixes (`UP_AD`, `UP_AK`, `UP_BL`), suggesting copy/paste drift. That is a documentation and usability risk even if encodings are correct. Queue metrics also mix occupancy-like and cycle-like semantics; misuse can lead to bad derived latency/occupancy calculations.

Study notes: treat this as a hardware event catalog, not a behavior spec. The most useful structure is by subsystem: ring utilization, queue depth/pressure, credit acquisition/use, and stalls. For performance analysis, pair occupancy accumulators with “cycles not empty/full” events, and use `CLOCKTICKS` as the normalization baseline.
