# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/data-fabric.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/data-fabric.json`
Defines package-level data fabric bandwidth-like counters for remote links and DRAM channels. Important symbols are `remote_outbound_data_controller_{0..3}` and `dram_channel_data_controller_{0..7}`, all with `PerPkg: "1"` and `Unit: "DFPMC"`. Integration role is to support recommended aggregate metrics such as `all_remote_links_outbound` and `nps1_die_to_dram`. Risks: the file only exposes raw packet/request counts, while byte scaling is deferred to metric `ScaleUnit`; the repeated “Controller 0” wording in DRAM descriptions suggests copy/paste metadata noise. Study notes: these are architecture-package counters, not core events, so grouping constraints matter.
