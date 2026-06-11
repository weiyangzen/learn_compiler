# Research: sources/binutils-gdb/gprofng/src/BaseMetric.cc

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/src/BaseMetric.cc`
- Purpose: implements metric definitions and derived-metric evaluation for analyzer-side profiling views.
- Important symbols/config:
  - `BaseMetric::init()` sets common defaults; `specify()` maps each `Type` to packet kind, expressions, units, precision, and user-visible names.
  - Constructors cover built-in metrics, hardware counters, and derived metrics.
  - `set_cond_spec()`, `set_val_spec()`, `set_expr_spec()` parse expressions through `dbeSession->ql_parse()`.
  - `Definition` implements a tiny expression tree for derived metrics, currently only primitive or divide.
- Dependencies/integration:
  - Pulls constants/types from session, expression parser, HWC definitions, and packet enums.
  - Uses many event-field names in strings (`MSTATE`, `EVT_TIME`, `HWCINT`, `OMPSTATE`, etc.), so it is tightly coupled to the query language and packet schema.
- Integration role: central registry of built-in metric semantics used by views, comparisons, and packet aggregation.
- Risks:
  - `last_id` is global static and not thread-safe.
  - Invalid metric expressions in `set_cond_spec()` / `set_val_spec()` call `abort()`, so malformed config is fatal.
  - Derived-metric parser only handles slash-separated division; unsupported forms silently return `NULL`.
  - Some boolean expressions rely on operator precedence in formatted strings, which is easy to misread.
- Study notes: start with `specify()` because it defines nearly all built-in metric behavior in one switch; then inspect `Definition::add_definition()` for the limited derived-metric grammar.
