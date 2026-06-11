# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/thead/yitian710/sys/ali_drw.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/thead/yitian710/sys/ali_drw.json`
Defines a non-core PMU unit `ali_drw` for T-Head Yitian710 DRAM/controller telemetry, keyed by `ConfigCode`, `Unit`, and `Compat`. Important symbols are HIF/DFI traffic events (`hif_rd`, `hif_wr`, `dfi_*`), DRAM command classes (`op_is_*`), queue/window/hazard events, rank power-state entry and residency counters, CHI interface packet counters, and the base clock `ddr_cycles`. Dependencies are the PMU device compatibility string `ali_drw_pmu` and perf’s support for unit-scoped events outside CPU core PMUs. Integration role is exposing SoC memory-controller behavior to perf users and to the companion metrics file. Risks are unit interpretation: some counts are 64-byte operations, some are cycles, some are commands, and mixing them without the description will be wrong. Study note: `ddr_cycles` is the natural normalizer; `hif_*` events are the natural bandwidth sources.
