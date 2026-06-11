# Research: sources/binutils-gdb/sim/erc32/help.c

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/erc32/help.c`
- Purpose: prints standalone SIS usage and interactive command help.
- Important symbols/config: `usage()` for process options and `gen_help()` for REPL commands; `ERRINJ` conditionally exposes the `error` command.
- Dependencies/integration: invoked from `sis.c` and `func.c` command handling.
- Risks: help text can drift from actual parser behavior; some abbreviations in help (`deb`, `hist`) depend on prefix matching in `exec_cmd`, not exact command strings.
- Study notes: useful as a quick map of the supported standalone commands, but the parser in `func.c` is the real source of truth.
