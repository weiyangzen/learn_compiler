# Research: sources/binutils-gdb/gold/testsuite/gc_dynamic_list_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/gc_dynamic_list_test.sh`
Purpose: post-link oracle for a `--gc-sections`/dynamic-list case. Key symbol is `check()`, which greps `gc_dynamic_list_test.stdout` for `keep`; integration is purely testsuite-side, asserting a kept symbol/section survives GC. Risk/study: only a positive presence check, so it depends on exact stdout formatting and gives no deeper reason for failure.
