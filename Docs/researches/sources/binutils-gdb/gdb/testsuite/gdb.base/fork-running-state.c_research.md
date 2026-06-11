# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/fork-running-state.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/fork-running-state.c`
Purpose: stress test for parent/child running-state bookkeeping immediately after `fork`. Key symbols/config: `save_parent`, `exit_if_relative_exits` set by GDB, `fork_child()`, `fork_parent()`, alarms to avoid endless hangs. Dependencies/integration: `fork`, `wait`, `kill`, `getppid`, signals. Risks/study notes: behavior changes materially when GDB toggles `exit_if_relative_exits`; designed to run forever otherwise.
