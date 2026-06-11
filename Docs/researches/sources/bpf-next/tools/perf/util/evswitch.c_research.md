# Research: sources/bpf-next/tools/perf/util/evswitch.c

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/evswitch.c`
- Purpose: implements “switch-on/switch-off” event gating used to discard samples outside a region delimited by named events.
- Important symbols/config:
  - `evswitch__discard()` toggles `discarding` state when designated `on`/`off` events arrive and optionally hides the boundary events themselves.
  - `evswitch__init()` resolves configured event names to `evsel*` via `evlist__find_evsel_by_str()`.
- Dependencies: `evlist`, `evsel`, standard error reporting.
- Integration role: small control-plane utility for perf views that only want samples after/before certain trigger events.
- Risks:
  - Behavior depends on event identity, not merely name text, after initialization.
  - If both on/off are set, initial `discarding` state comes from `on_name` presence.
- Study notes:
  - Simple state machine; easiest understood by tracing `discarding` transitions.
