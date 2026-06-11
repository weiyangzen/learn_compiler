# Research: sources/bpf-next/tools/perf/util/string2.h

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/string2.h`
- Purpose: declarations for the generic string helper layer.
- Important symbols/config: exposes matching APIs, integer-expression string builders, escape-aware search/dup helpers, `hex()`, and `strreplace_chars()`. Inline helpers include `strisglob()`, `asprintf_expr_in_ints()`, and `asprintf_expr_not_in_ints()`.
- Dependencies/integration: acts as the shared include surface for filter/parser code across perf.
- Risks/study notes: declares `asprintf__tp_filter_pids()` but that implementation is outside this subset.
