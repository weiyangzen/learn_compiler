# Research: sources/bpf-next/tools/perf/builtin-help.c

Source group: `group-004441-a214a0daa8d2`
Grouped report: `Docs/researches/groups/group-004441-a214a0daa8d2_research.md`

## `sources/bpf-next/tools/perf/builtin-help.c`
- Purpose: implements `perf help`, including command listing plus man/info/html dispatch with config-driven viewer selection.
- Important symbols/config:
  - `enum help_format` and `parse_help_format()` control output backend.
  - Linked lists `man_viewer_list` and `man_viewer_info_list` store configured viewer order and per-viewer path/cmd metadata.
  - `perf_help_config()` reads `help.format`, `man.viewer`, and `man.<tool>.{path,cmd}`.
- Dependencies/integration:
  - Uses subcmd helpers for command discovery (`load_command_list`), option parsing, command execution, and web browsing.
  - Uses `system_path(PERF_MAN_PATH|PERF_INFO_PATH|PERF_HTML_PATH)` to locate packaged docs.
  - Viewer executors wrap external tools: `man`, `emacsclient`/Woman, `konqueror`, arbitrary shell cmd, or `web--browse`.
- Control flow:
  - `cmd_help()` loads command lists, reads config, parses `--all/--man/--web/--info`, then either prints command lists or dispatches to `show_man_page`, `show_info_page`, or `show_html_page`.
  - `cmd_to_page()` normalizes `perf diff` -> `perf-diff` style manpage names.
- Risks:
  - Many exec paths do not return on success; failure behavior depends on external binaries and environment variables like `MANPATH`, `INFOPATH`, `DISPLAY`, `PERF_MAN_VIEWER`.
  - Manual linked-list allocations are never reclaimed, though the process is short-lived.
  - Config parsing for `man.*` is permissive and may silently degrade to warnings for unsupported viewers.
- Study notes:
  - Useful for seeing how perf layers builtins with external documentation tooling.
  - The viewer config model distinguishes supported named viewers from arbitrary command strings.
