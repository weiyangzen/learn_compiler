# Research: sources/bpf-next/tools/perf/util/evsel_config.h

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/evsel_config.h`
- Purpose: defines per-event configuration terms collected during event parsing and later applied by `evsel__config()`.
- Important symbols/config:
  - `enum evsel_term_type` enumerates supported per-event overrides such as period/freq/time/callgraph/branch/AUX/config-bit tracking/ratio-to-prev.
  - `struct evsel_config_term` stores term kind, value union, `weak` override semantics, and `free_str` ownership.
  - `evsel__get_config_term()` macro maps friendly names to enum values.
- Dependencies: linked-list infrastructure and `evsel.c` application logic.
- Integration role: decouples parser-time syntax handling from later attr materialization.
- Risks:
  - Union-based storage requires exact term/type matching.
  - `weak` semantics are subtle and interact with global CLI options.
- Study notes:
  - Cross-reference each enum arm with the switch in `evsel__apply_config_terms()`.
