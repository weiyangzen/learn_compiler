# Research: sources/bpf-next/tools/perf/arch/x86/util/intel-pt.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/intel-pt.c`
- Purpose: full Intel PT recorder backend for perf, covering default config synthesis, PMU config validation, AUX metadata packing, switch-event tracking, sample/snapshot/full-trace sizing, and snapshot wrap detection.
- Important symbols/configuration: `intel_pt_recording`, config parsers (`intel_pt_parse_terms*()`), `intel_pt_default_config()`, `intel_pt_info_fill()`, `intel_pt_recording_options()`, sched-switch helpers, snapshot reference-buffer machinery, and `intel_pt_recording_init()` with `default_aux_sample_size = 4096`.
- Dependencies/integration/risks: integrates with sysfs PMU caps/format files, CPUID leaf `0x15`, perf switch-event/text-poke capabilities, and perf config key `intel-pt.all-switch-events`; major study points are complex mode interactions (`snapshot`, `sample`, `full_auxtrace`) and the two snapshot wrap paths (reference-buffer compare vs. nonzero-tail heuristic). `intel_pt_alloc_snapshot_refs()` has the same apparent old-array leak pattern as BTS.
