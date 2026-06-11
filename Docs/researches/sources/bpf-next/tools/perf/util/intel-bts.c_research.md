# Research: sources/bpf-next/tools/perf/util/intel-bts.c

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/intel-bts.c`
- Purpose: perf auxtrace consumer for Intel BTS branch trace data, converting raw BTS buffers into synthesized perf samples and error events.
- Important symbols: `struct intel_bts`, `struct intel_bts_queue`, `struct branch`; core hooks include `intel_bts_process_event`, `intel_bts_process_auxtrace_event`, `intel_bts_flush`, `intel_bts_process_auxtrace_info`; synthesis path uses `intel_bts_synth_branch_sample()`.
- Dependencies: perf auxtrace/session/event infrastructure, thread and machine memory lookup, `intel_pt_get_insn()` from the PT instruction decoder, TSC conversion, and synthetic event helpers.
- Integration role: wires BTS into `session->auxtrace`, manages per-queue buffers and heap ordering, repairs snapshot overlap, decodes branch direction/type, optionally feeds thread-stack state, and emits synthesized `branches` samples.
- Risks: assumes fixed `struct branch` layout and little-endian BTS records; snapshot overlap handling is simplistic byte matching on branch-sized boundaries; split buffers are explicitly unsupported; instruction fetch failures can degrade branch classification.
- Study notes: follow `intel_bts_process_queue()` for runtime flow, and `intel_bts_process_auxtrace_info()` for initialization/config propagation from AUXTRACE_INFO.
