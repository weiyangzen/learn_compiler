# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/cond-eval-mode.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/cond-eval-mode.c`
Purpose: hot-loop target for conditional breakpoint evaluation mode tests. Key symbols/config: globals `global`, `cond_global`, functions `foo`, `bar`, `test`, main loop of 1000 iterations. Dependencies/integration: none external; repeated calls provide many breakpoint hits. Risks/study notes: only `foo` mutates state, so conditions can distinguish side-effectful versus pure paths.
