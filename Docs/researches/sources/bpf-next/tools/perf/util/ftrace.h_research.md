# Research: sources/bpf-next/tools/perf/util/ftrace.h

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/ftrace.h`
- Purpose: shared state definition for perf ftrace functionality, including latency profiling and graph/filter configuration.
- Important symbols/config:
  - `struct perf_ftrace` aggregates target selection, tracer name, multiple function/event filter lists, profile hash, buffer sizing, inheritance, time units, latency histogram configuration, and function-graph options.
  - `struct filter_entry` is the list payload for named filter collections.
  - Conditional BPF latency API: real declarations under `HAVE_BPF_SKEL`, stubbed `-1` inline fallbacks otherwise.
  - `NUM_BUCKET` defines histogram size.
- Dependencies: `target.h`, list API, `hashmap`, optional BPF skeleton support.
- Integration role: configuration/state hub for commands implementing ftrace and BPF-backed latency views.
- Risks:
  - Header only; lifecycle/ownership rules for the many lists and `profile_hash` are not visible here.
  - Typo in forward declaration `struct hashamp;` is suspicious though harmless if unused.
- Study notes:
  - This file is mostly a data contract; real behavior needs matching implementation files not shown here.
