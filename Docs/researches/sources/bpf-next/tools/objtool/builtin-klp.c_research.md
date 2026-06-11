# Research: sources/bpf-next/tools/objtool/builtin-klp.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/builtin-klp.c`
- Purpose: Dispatch layer for `objtool klp` subcommands.
- Important symbols: `struct subcmd`, `subcmds[]`, `cmd_klp()`, `cmd_klp_usage()`.
- Dependencies: Livepatch handlers `cmd_klp_diff` and `cmd_klp_post_link`.
- Integration role: Keeps livepatch tooling separate from the main `check` action while reusing the same binary.
- Risks: Very thin wrapper; unrecognized subcommands immediately terminate via `exit(1)` in usage helper.
- Study notes: Manifest-visible behavior is only command routing; actual KLP semantics live elsewhere.
