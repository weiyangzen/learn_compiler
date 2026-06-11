# Research: sources/bpf-next/tools/lib/subcmd/run-command.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/run-command.c`
Purpose: fork/exec wrapper for running child processes with configurable stdio pipes, cwd, environment overrides, and optional subcommand execution. Important symbols: `start_command()`, `finish_command()`, `run_command()`, `check_if_command_finished()`, `run_command_v_opt()`, and the `child_process` contract from the header. Dependencies/integration: uses `exec-cmd` for external subcommands, `str_error_r()` for messages, and Linux `/proc/<pid>/status` optimization for nonblocking completion checks. Risks/study notes: fd ownership rules are subtle but documented; child setup calls `die()` on `chdir` failure in the child path, which exits rather than surfacing a structured error code.
