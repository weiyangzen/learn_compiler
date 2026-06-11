# Research: sources/binutils-gdb/gdb/mi/mi-cmd-env.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-cmd-env.c`
- Purpose: implements MI environment and inferior-tty commands.
- Important symbols/config: `orig_path` caches startup `PATH` for reset; `env_execute_cli_command` preserves old behavior for some commands by delegating to CLI; `mi_cmd_env_path` and `mi_cmd_env_dir` prepend paths, optionally resetting first; `mi_cmd_inferior_tty_set/show` manage inferior TTY.
- Dependencies: inferior environment API, `add_path`, source-path globals, CLI `execute_command`.
- Integration role: MI wrapper around process environment/source-path/working-directory state.
- Risks: `orig_path` is process-global and captured at init, not per inferior; path manipulation prepends in reverse loop order so input ordering matters; some behavior still relies on CLI command execution instead of pure MI-native logic.
- Study notes: this file shows where MI intentionally reuses CLI semantics rather than reimplementing them.
