# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/uncore-io.json

Source group: `group-004502-a842c485e8e1`
Grouped report: `Docs/researches/groups/group-004502-a842c485e8e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/uncore-io.json`
- Purpose: enumerates Ivytown uncore `R2PCIe` PMU events for PCIe/ring traffic, queueing, credits, and NACK behavior; this is a data table consumed by `perf` rather than executable logic.
- Important symbols/configuration: every record carries `EventName`, `EventCode`, optional `UMask`, `Counter` availability, `PerPkg=1`, and `Unit=R2PCIe`. The event families are coherent: `UNC_R2_CLOCKTICKS`, `UNC_R2_IIO_CREDITS_*`, `UNC_R2_RING_{AD,AK,BL,IV}_USED.*`, ingress `UNC_R2_RxR_*`, and egress `UNC_R2_TxR_*`.
- Dependencies/integration: depends on perf’s x86 PMU event parser understanding Intel uncore JSON fields and mapping `R2PCIe` to the hardware PMU unit. The `Counter` masks matter because some events are restricted to counters `0` or `0,1`, while ring-usage events usually allow `0-3`.
- Integration role: supplies the symbolic event catalog that higher-level tooling can expose as `perf stat -e ...`; the ring-direction/polarity variants encode hardware filter selections via `UMask` instead of separate runtime parameters.
- Risks: several metrics are easy to misuse because similarly named events count different things: `*_ACQUIRED` is count-based, `*_USED` is cycle-based, `*_REJECT` is backpressure, and ring `*_USED` semantics differ for `IV` versus `AD/AK/BL` sinking/sending behavior. Counter restrictions also mean naive grouping can force multiplexing or fail scheduling.
- Study notes: the file is organized around three main hardware models: credit flow into IIO, ring occupancy by direction/virtual ring/polarity, and ingress/egress queue health. The `UMask` bit patterns (`0x33`, `0xcc`, etc.) are worth recognizing because they encode combined directional filters.
