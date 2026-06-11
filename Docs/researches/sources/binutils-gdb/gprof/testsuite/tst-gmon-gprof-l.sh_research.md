# Research: sources/binutils-gdb/gprof/testsuite/tst-gmon-gprof-l.sh

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/testsuite/tst-gmon-gprof-l.sh`
Purpose: validates line-granularity execution counts from `gprof -l -C`.

Important behavior: runs the instrumented binary to create `gmon.out`, extracts `executions` lines with `awk`, sorts them, and compares against expected `(line, function, count)` tuples; accepts either normal or PowerPC function-descriptor names (`f1` vs `.f1`).

Dependencies/integration: exercises runtime profiling plus `gprof` line-symbol lookup.

Risks/study notes: text parsing is output-format-sensitive; changes in user-visible formatting will break the test even if semantics are unchanged.
