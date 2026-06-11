# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/data-fabric.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/data-fabric.json`
Same structural role as Zen 1 data fabric: package-level remote-link and DRAM-channel packet counters on `DFPMC`. Important symbols are the repeated `remote_outbound_data_controller_*` and `dram_channel_data_controller_*` families with `PerPkg: "1"`. It integrates directly into Zen 2 recommended bandwidth-like aggregate metrics. Risks: as with Zen 1, raw counts are not already bytes, and the description repetition suggests metadata should be trusted mainly for field identity rather than prose quality. Study notes: the close match to Zen 1 suggests metric portability at this layer.
