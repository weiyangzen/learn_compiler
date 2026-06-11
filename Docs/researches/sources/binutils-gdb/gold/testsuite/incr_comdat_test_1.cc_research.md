# Research: sources/binutils-gdb/gold/testsuite/incr_comdat_test_1.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/incr_comdat_test_1.cc`
Purpose: driver for incremental-link/comdat updates. Important pieces are template `GetMax`, class `A::sum` with a function-local static `total`, external `foo()`, and `CHECK_EQ` assertions expecting stable state across calls; integration is to catch incorrect handling of comdat/template/static data in incremental relinks. Risk/study: expected values encode behavior of companion versions exactly.
