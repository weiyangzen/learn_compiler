# Research: sources/bpf-next/tools/lib/subcmd/exec-cmd.h

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/exec-cmd.h`
Purpose: public header for the execution/path helpers in `exec-cmd.c`. Important symbols: init/setup routines, `execv_cmd()`/`execl_cmd()`, and ownership note that `get_argv_exec_path()` / `system_path()` return malloc’d strings. Dependencies/integration: consumed across the subcmd library and by tools embedding it. Risks/study notes: API exposes global configuration side effects (`setenv`, PATH mutation) rather than a pure context object.
