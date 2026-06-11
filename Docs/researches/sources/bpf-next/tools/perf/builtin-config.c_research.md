# Research: sources/bpf-next/tools/perf/builtin-config.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/builtin-config.c`
- Purpose: reads, lists, queries, and rewrites perf config files, targeting either user or system scope.
- Important symbols/config: `use_system_config`, `use_user_config`; `ACTION_LIST`; `set_config()` rewrites a config file from an in-memory `perf_config_set`; `show_spec_config()` and `show_config()` print queried/all entries; `parse_config_arg()` validates `section.name[=value]`; `perf_config__set_variable()` is a reusable setter helper; `cmd_config()` implements CLI behavior.
- Dependencies: perf config set API, cache path helpers, parse-options, debug/string helpers.
- Integration role: simple config editor/viewer for `.perfconfig` or system perf config.
- Risks: `set_config()` rewrites the whole target file and emits only entries with values; when not using `--system`, system-derived entries are filtered on write, which can change effective config layering; parser only accepts dotted keys and simple `=` splitting.
- Study notes: config scope selection is exclusive, and absent explicit scope defaults to the user config path under `$HOME`.
