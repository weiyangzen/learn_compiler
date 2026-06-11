# Research: sources/binutils-gdb/gprof/testsuite/tst-gmon-gprof-l2.sh

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/testsuite/tst-gmon-gprof-l2.sh`
Purpose: same validation as `tst-gmon-gprof-l.sh`, but against the stripped binary with separated debug info.

Important behavior: confirms `gprof` still resolves line/function counts after debug info is moved out and linked back with `gnu_debuglink`.

Dependencies/integration: specifically covers `corefile.c` separated-debug-file support.

Risks/study notes: test only covers debuglink-based separation as built in `Makefile.am`; it does not independently validate altlink/build-id fallback paths.
