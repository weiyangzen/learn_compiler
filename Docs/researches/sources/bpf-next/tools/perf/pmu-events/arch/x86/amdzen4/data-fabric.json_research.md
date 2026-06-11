# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/data-fabric.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/data-fabric.json`
- Purpose: large Zen 4 Data Fabric uncore table for DRAM/coherent-station traffic, DMA via IOMs, CPU-moderator interface traffic, and inter-socket xGMI traffic.
- Important symbols/config: repeated indexed families such as `local/remote_processor_*_cs*`, `*_iom*`, `*_ccm*`, and `*_link*`; all entries are `PerPkg` and `Unit: DFPMC`, so they are package-level inputs to bandwidth metrics.
- Dependencies/integration/risks: `recommended.json` turns these long enumerations into readable aggregate throughput metrics; the main maintenance risk is copy/paste drift across dozens of nearly identical lines, especially because descriptions encode beat size differences.
