# Research: sources/bpf-next/drivers/bus/mhi/Kconfig

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/Kconfig`
- Purpose: top-level Kconfig aggregator for MHI bus support.
- Important symbols/config: it simply sources `drivers/bus/mhi/host/Kconfig` and `drivers/bus/mhi/ep/Kconfig`.
- Dependencies/integration: host and endpoint feature selection is delegated entirely to the subtrees.
- Study notes: there is no direct config symbol here; the file is purely menu composition.
