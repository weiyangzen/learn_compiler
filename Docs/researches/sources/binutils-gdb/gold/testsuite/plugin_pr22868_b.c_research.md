# Research: sources/binutils-gdb/gold/testsuite/plugin_pr22868_b.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_pr22868_b.c`
Purpose: dual-mode source compiled both as IR metadata (`-DIR`) and as replacement object. `PROTECTED` expands to protected visibility only under `IR`; integration is to test whether plugin replacement without protected visibility still inherits protected from IR symbol declarations. Study note: preprocessor-controlled semantic mismatch is intentional.
