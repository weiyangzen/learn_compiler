# Research: sources/binutils-gdb/gold/testsuite/plugin_pr22868.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_pr22868.sh`
Purpose: verifies protected visibility is preserved if any IR file declared it protected. It checks `plugin_pr22868.stdout` for `PROTECTED.*foo`; integration is a textual symbol-table oracle over plugin replacement-object behavior. Study note: this is a visibility-merging regression test.
