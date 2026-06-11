# Research: sources/binutils-gdb/gprof/testsuite/tst-gmon-gprof.sh

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/testsuite/tst-gmon-gprof.sh`
Purpose: validates plain execution-count output from `gprof -C`.

Important behavior: runs the program, parses `executions` lines into `(function, count)`, sorts, and compares against expected call counts; includes PowerPC dot-name fallback.

Dependencies/integration: basic end-to-end smoke test for `gprof` call counting.

Risks/study notes: same output-format fragility as the line-granularity tests.
