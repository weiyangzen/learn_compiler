# Research: sources/bpf-next/tools/perf/util/expr.c

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/expr.c`
- Purpose: expression parser/runtime support for perf metrics, including identifier tracking, value accumulation, lazy metric references, literals, and event-existence probes.
- Important symbols/config:
  - `struct expr_id_data` distinguishes raw values, metric references, and resolved reference values.
  - Hash-backed identifier sets/maps: `ids__new/free/insert/union`.
  - Context mutation: `expr__add_id*()`, `expr__add_ref()`, `expr__del_id()`.
  - Resolution path: `expr__resolve_id()` recursively computes referenced metrics via `expr__parse()`.
  - Parser entrypoints: `expr__parse()`, `expr__find_ids()`, internal `__expr__parse()` using flex/bison scanners.
  - Runtime helpers: `expr__get_literal()`, `expr__has_event()`, `expr__strcmp_cpuid_str()`.
- Dependencies: generated parser/lexer (`expr-bison.h`, `expr-flex.h`), `metricgroup`, `evlist`/`parse_event`, tool PMU runtime reads, local `hashmap`, CPUID helpers.
- Integration role: central metric-expression engine for perf stat/metric evaluation and dependency discovery.
- Risks:
  - Recursive reference resolution mutates `kind` to `REF_VALUE`; cycles rely on parser failure behavior rather than explicit cycle detection.
  - `ids__union()` frees both maps on insertion error, so callers must treat failure as consuming inputs.
  - `expr__has_event()` constructs a temporary `evlist` and parses candidate events, which is relatively expensive and parser-coupled.
- Study notes:
  - Separate “find ids” mode from “evaluate expression” mode; `compute_ids` changes parser semantics significantly.
  - The hashmap stores owned keys/data, but reference payload strings deliberately alias PMU event metadata.
