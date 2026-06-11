# Research: sources/bpf-next/tools/lib/subcmd/pager.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/pager.c`
Purpose: optional pager integration for CLI tools, including pager discovery, process spawning, and cleanup on signals/exit. Important symbols: `pager_init()`, `force_pager()`, `setup_pager()`, `pager_get_columns()`, `pager_preexec()`, and the `child_process`-based pager subprocess. Dependencies/integration: built on `run-command`, `sigchain`, and `subcmd_config`; it rewires stdout/stderr through the pager pipe. Risks/study notes: pager selection is environment- and tty-sensitive; the implementation mutates process-global fds and signal handling, so it is not suitable for library-style multitenant use.
