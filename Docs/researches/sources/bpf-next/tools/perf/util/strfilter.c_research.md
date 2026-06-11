# Research: sources/bpf-next/tools/perf/util/strfilter.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/strfilter.c`
- Purpose: parses boolean combinations of glob rules into a filter tree and evaluates/reconstructs them.
- Important symbols/config: operators are `|`, `&`, `!`; parsing is done by `strfilter_node__new()` with recursive handling of parentheses; public APIs are `strfilter__new()`, `strfilter__or()`, `strfilter__and()`, `strfilter__compare()`, and `strfilter__string()`.
- Dependencies/integration: depends on string helpers like `skip_spaces()` and `strglobmatch()`, plus Linux ctype/string/zalloc helpers. It is a reusable predicate layer for string filtering elsewhere in perf.
- Risks/study notes: parser is hand-written and precedence is encoded structurally rather than via a formal grammar, so malformed input paths deserve close reading. Error signaling distinguishes parse errors from OOM by whether the returned error pointer is `NULL`.
