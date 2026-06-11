# Research: sources/bpf-next/tools/perf/perf.c

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/perf.c`
Purpose: main `perf` executable entrypoint and command dispatcher.

Important symbols/configuration:
- `commands[]` maps subcommand names to builtin handlers or `NULL` for external dashed commands (`archive`, `iostat`).
- `handle_options()` processes global options before subcommand dispatch: pager, exec/html paths, debugfs/buildid dir, debug settings, list-cmds/list-opts.
- `run_builtin()`, `handle_internal_command()`, and `execv_dashed_external()` implement builtin-first then external fallback dispatch.
- `check_pager_config()` / `check_browser_config()` consult perf config for UI behavior.
- `main()` initializes perf/libsubcmd/libperf, loads config, handles `perf-foo` argv0 form, resolves unknown commands through help suggestions, and loops through dispatch.

Dependencies:
- Builtin command prototypes from `builtin.h`.
- Perf config/debug/UI/helpers, run-command/parse-options/help infra, tracing path/build-id env, libperf print hook.
- `perf-sys.h` is included but not visibly used in this file.

Integration role:
- Central command hub for the entire tool; it is the bridge between CLI UX, config, and subcommand execution model.

Risks:
- Global-option parsing mutates `argv` in place and mixes builtin/external semantics; subtle behavior changes can affect shell completion and subcommand compatibility.
- Command availability is compile-time feature gated with preprocessor conditionals.
- External command fallback depends on PATH and dashed-command naming.

Study notes:
- `--list-cmds` and `--list-opts` are machine-readable surfaces used by the completion script.
- `perf-<cmd>` argv0 aliasing and special `trace` fast path are worth noting.
