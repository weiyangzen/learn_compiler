# Research: sources/binutils-gdb/gold/testsuite/plugin_test_1.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_1.sh`
Purpose: oracle for baseline plugin API behavior using `.syms` sidecar files. It checks plugin stderr for API/gold versions, option propagation, claim-hook calls, symbol resolutions, new-input additions, and cleanup; integration is end-to-end validation of `plugin_test.c`. Risk/study: all expectations are exact-string based.
