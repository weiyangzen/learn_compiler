# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-io.json

Source group: `group-004492-c1d94bd4eda4`
Grouped report: `Docs/researches/groups/group-004492-c1d94bd4eda4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-io.json`
- Purpose: data-only PMU event table for HaswellX `R2PCIe` uncore I/O/ring-stop monitoring.
- Important symbols/config: every record uses `EventName`, `EventCode`, optional `UMask`, `Counter`, `PerPkg=1`, `Unit="R2PCIe"`. Event families include `UNC_R2_CLOCKTICKS`, IIO credit acquisition/usage, ring utilization for `AD/AK/BL/IV`, ingress (`RxR_*`), egress (`TxR_*`), SBo credit occupancy/stalls, and NACK/bounce counters.
- Dependencies/integration: depends on the perf PMU-events JSON schema and HaswellX uncore PMU naming; intended to expose package-scoped aliases for the R2PCIe block.
- Risks: several tail entries look copy-pasted or mislabeled, especially `UNC_R2_TxR_NACK_CW.*` where `BriefDescription`, `EventName`, and `PublicDescription` disagree on direction/ring (`UP_AD`, `UP_AK`, `UP_BL` vs “CCW/CW” text). Counter availability is uneven (`0` only, `0,1`, or `0-3`), so not all related metrics can be collected simultaneously. Some occupancy/latency interpretations require pairing multiple events rather than standalone use.
- Study notes: read this by `EventCode` families rather than alphabetically. `0x7/0x8/0x9/0xA` are ring-use variants differentiated mostly by `UMask`; `0x32/0x33` are “credits used/acquired”; ingress and egress queue analysis usually needs `CYCLES_NE`, `INSERTS`, and `OCCUPANCY` together.
