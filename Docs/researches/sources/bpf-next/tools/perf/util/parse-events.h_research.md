# Research: sources/bpf-next/tools/perf/util/parse-events.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/parse-events.h`
- Purpose: public parser API plus grammar-side data structures for parsed terms, errors, modifiers, and parse state.
- Important symbols: `struct parse_events_term`, `struct parse_events_terms`, `struct parse_events_state`, `struct parse_events_modifier`, `struct parse_events_error`, and the large API surface around parsing, term construction/cloning, modifiers, and error reporting.
- Dependencies/integration: shared by CLI parsing, grammar actions, PMU parsing, and test/probe code.
- Risks/study notes: many APIs transfer ownership of heap strings; `parse_events_state` includes testing knobs (`fake_pmu`, `fake_tp`) that materially change validation behavior.
