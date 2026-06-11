# Research: sources/bpf-next/tools/perf/util/help-unknown-cmd.c

Source group: `group-004553-68870d054020`
Grouped report: `Docs/researches/groups/group-004553-68870d054020_research.md`

## `sources/bpf-next/tools/perf/util/help-unknown-cmd.c`
- Purpose: handles unknown `perf` subcommands by loading known command names, computing edit distances, printing suggestions, and optionally auto-correcting based on config.
- Important symbols/config: `autocorrect` is filled from `help.autocorrect`; `help_unknown_cmd()` is the entry point; `add_cmd_list()` merges builtin/external command lists; `levenshtein_compare()` reuses `cmdname->len` to sort by distance then lexicographically.
- Dependencies/integration: uses perf config loading, `subcmd/help.h` command discovery, `levenshtein()` scoring, and the shared `cmdnames`/`cmdname` structures from the command subsystem.
- Risks/study notes: suggestion quality depends on a hardcoded `best_similarity < 6` threshold. The code mutates `cmdname->len` from “name length” into “distance”, which is fine locally but worth remembering if tracing later consumers.
