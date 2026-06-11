# Research: sources/bpf-next/tools/perf/util/expr.h

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/expr.h`
- Purpose: public API for metric expression parsing and identifier management.
- Important symbols/config:
  - `struct expr_scanner_ctx` carries parser runtime knobs like CPU list, runtime mode, system-wide mode, and test mode.
  - `struct expr_parse_ctx` owns the identifier hashmap plus scanner context.
  - Declares all add/get/resolve/parse helpers and value accessors.
- Dependencies: forward declarations only; implementation details remain in `expr.c`.
- Integration role: minimal interface used by metricgroup/stat code and parser glue.
- Risks:
  - Header exposes `struct expr_id_data` only opaquely, so callers must use helpers rather than inspect internals.
- Study notes:
  - Good starting point before digging into the flex/bison grammar, if that is studied later.
