# Research: sources/bcc/examples/perf/ipc.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/perf/ipc.py`
- Purpose: measures per-call instructions-per-cycle around a traced user-space function using perf hardware counters plus uprobes.
- Key symbols/config: BPF perf arrays `clk` and `inst`, perf-output `output`, percpu array `data`; `trace_start()` snapshots cycles/instructions/time and `trace_end()` submits deltas; Python opens perf events for `CPU_CYCLES` and `INSTRUCTIONS`.
- Integration/risk/study notes: comments correctly call out multiplexing and relocation caveats; per-CPU storage means accuracy assumes entry/exit occur on the same CPU or at least read the same per-CPU slots.
