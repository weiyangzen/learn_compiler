# Research: sources/bpf-next/tools/perf/util/parse-events.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/parse-events.c`
- Purpose: the core event-string parser and event-construction pipeline for perf, covering legacy events, PMU events, wildcard PMUs, tracepoints, breakpoints, config terms, modifiers, regrouping, and parser error reporting.
- Important symbols: `__parse_events`, `parse_events_add_pmu`, `parse_events_add_numeric`, `parse_events_add_tracepoint`, `parse_events_add_breakpoint`, `parse_events_multi_pmu_add*`, `parse_events_terms`, `parse_events__modifier_*`, `parse_events_error__*`, `parse_events__sort_events_and_fix_groups`.
- Dependencies/integration: bridges lexer/bison output (`parse-events-flex/bison`) to `evsel`/`evlist`, PMU alias resolution, CPU-map parsing, BPF/address filters, branch option parsing, tracepoint enumeration, and architecture-specific grouping rules (`arch_evlist__cmp`, `arch_evlist__must_be_in_group`, required events).
- Risks/study notes: this file owns much of perf’s CLI/event grammar complexity; term validation is context-sensitive (`config_term_common`, `_pmu`, `_tracepoint`); regrouping can rewrite user-requested groups based on PMU boundaries; several paths intentionally keep partially built evlists on error so callers can clean them up.
