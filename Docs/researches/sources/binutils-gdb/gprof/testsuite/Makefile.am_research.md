# Research: sources/binutils-gdb/gprof/testsuite/Makefile.am

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/testsuite/Makefile.am`
Purpose: automake source for the `gprof` testsuite.

Important configuration: builds `tst-gmon` with `-O2 -fno-omit-frame-pointer -pg -g`; `NATIVE` gates all tests; creates a stripped-plus-separate-debug-info copy (`tst-gmon2` + `tst-gmon2.debug`) to validate debuglink handling. `.NOTPARALLEL` is explicit because tests share `gmon.out`.

Dependencies/integration: runs shell tests against the built `../gprof$(EXEEXT)`.

Risks/study notes: tests are tightly coupled to profiling instrumentation and exact call-graph expectations, so compiler or architecture changes can perturb them.
