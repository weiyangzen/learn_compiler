# Research: sources/bpf-next/tools/perf/perf-completion.sh

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/perf-completion.sh`
Purpose: bash/zsh completion for the `perf` CLI.

Important symbols/configuration:
- Provides compatibility shims for `_get_comp_words_by_ref` and `__ltrim_colon_completions`.
- `__perf_main()` drives completion logic: top-level commands/options, subcommands, event names, pfm events, metrics, and subcommand-specific options.
- Event completion uses `perf list --raw-dump ...`; for non-aarch64 it also reads `/sys/bus/event_source/devices/cpu/events`.
- Handles both bash `complete` and zsh `compdef`.

Dependencies:
- Runtime `perf --list-cmds`, `--list-opts`, `perf list --raw-dump`.
- Shell completion frameworks for bash and zsh.

Integration role:
- Improves shell UX; relies on `perf.c` exposing `--list-cmds`/`--list-opts`.

Risks:
- Shell- and platform-specific behavior, especially around `COMP_WORDBREAKS`, event naming, and zsh emulation.
- Completion correctness depends on `perf` command output stability.

Study notes:
- The script’s event completion reveals intended machine-readable CLI surfaces from `perf.c`.
