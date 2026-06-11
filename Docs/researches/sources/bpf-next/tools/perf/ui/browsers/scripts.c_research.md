# Research: sources/bpf-next/tools/perf/ui/browsers/scripts.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/browsers/scripts.c`
Purpose: discover runnable perf scripts, expose them in a popup, and execute them with context-sensitive arguments.

Important symbols/configuration: `attr_to_script()` derives extra `perf script -F` flags from event attributes; `scripts_config()` loads user-configured `scripts.*`; `find_scripts()` scans installed script directories and filters by event compatibility using `check_ev_match()`; `list_scripts()`, `run_script()`, and `script_browse()` drive execution.

Dependencies/integration: depends on `perf_session`, `perf_data`, `evlist`/`evsel`, current `input_name`, `symbol_conf.inline_name`, S-Lang TTY reset/re-init, and external script layout under `.../scripts/<lang>/`.

Risks: `run_script()` uses `system()`, so command construction is security-sensitive; `find_scripts()` has fixed limits (`SCRIPT_MAX_NO`, path/name lengths); `check_ev_match()` parses `*-record` files heuristically and may miss future syntax.

Study notes: important for understanding how UI “run script” actions turn perf metadata into script command lines.
