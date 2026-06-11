# Research: sources/bcc/examples/lua/uprobe-readline-perf.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/uprobe-readline-perf.lua`
- Purpose: Lua uretprobe example that emits bash `readline()` results through a perf-event array.
- Key symbols/config: `sample_t` struct, `events = bpf.map('perf_event_array')`, uprobe copies `ptregs.ax` into the sample and calls `perf_submit`.
- Integration/risk/study notes: x86-register-specific (`ax`) and return-probe-specific; unlike trace_pipe variants, this uses structured binary events.
