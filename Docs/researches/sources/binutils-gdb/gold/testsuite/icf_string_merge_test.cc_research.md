# Research: sources/binutils-gdb/gold/testsuite/icf_string_merge_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_string_merge_test.cc`
Purpose: checks ICF behavior with merged string sections where relocation addends should be ignored. Important data are `str1/str2/str3` and functions `get1/get2/get3`; integration is that none of the getters should become identical after string merging. Risk/study: the string suffix overlap is deliberate to stress merge-section addressing.
