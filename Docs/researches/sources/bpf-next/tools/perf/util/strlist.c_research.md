# Research: sources/bpf-next/tools/perf/util/strlist.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/strlist.c`
- Purpose: ordered/set-like string collection built on the generic red-black list helper, with optional file-backed population.
- Important symbols/config: internal node lifecycle hooks (`strlist__node_new/delete/cmp`) back the `rblist`; public behaviors include `strlist__add()`, `strlist__load()`, `strlist__find()`, `strlist__remove()`, `strlist__new()`, and indexed access via `strlist__entry()`.
- Dependencies/integration: depends on `rblist`, stdio/unistd, and `asprintf`; `strlist__parse_list_entry()` supports `file://` URIs and optional `dirname` substitution from `strlist_config`.
- Risks/study notes: `strlist__parse_list()` leaks the duplicated `list` string on early parse error because it returns without freeing `sdup`. Semantics of `file_only` are easy to miss: when `dirname` is set, unresolved entries are either rejected or added literally depending on that flag.
