# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/data-fabric.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/data-fabric.json`
- Purpose: small Zen 3 Data Fabric uncore table on `DFPMC`, package-scoped with `PerPkg`.
- Important symbols/config: four `remote_outbound_data_controller_*` events model remote-link 32B traffic, and eight `dram_channel_data_controller_*` events model DRAM-channel 64B traffic.
- Dependencies/integration/risks: `recommended.json` sums these into node-level bandwidth metrics; the file is repetitive and visibly copy-pasted, with controller `1..7` descriptions still saying “Controller 0,” which is harmless to encoding but risky for readers.
