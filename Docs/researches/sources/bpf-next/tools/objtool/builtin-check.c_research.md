# Research: sources/bpf-next/tools/objtool/builtin-check.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/builtin-check.c`
- Purpose: CLI entrypoint for `objtool check`, including option parsing, environment overrides, backup creation, and top-level run sequencing.
- Important symbols: global `opts`, `cmd_parse_options()`, `opts_valid()`, `objtool_run()`, `make_backup()`, `copy_file()`.
- Dependencies: `subcmd/parse-options`, `check()`, `orc_dump()`, ELF open/write/close helpers, and libc file APIs.
- Integration role: Governs feature enablement and preconditions before any object analysis runs.
- Risks: `OBJTOOL_ARGS` parsing mutates the environment string in place via `*env = '\0'`; valid for process-local env memory but easy to miss. `copy_file()` returns early on failures without closing already-open fds in some branches.
- Study notes: Action validation is strict. Many checks require `--link`, and `--dump` is mutually exclusive with analysis actions.
