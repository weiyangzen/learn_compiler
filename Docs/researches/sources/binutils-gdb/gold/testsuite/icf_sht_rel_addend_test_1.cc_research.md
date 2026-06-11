# Research: sources/binutils-gdb/gold/testsuite/icf_sht_rel_addend_test_1.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_sht_rel_addend_test_1.cc`
Purpose: first half of the `SHT_REL` addend regression. It defines `bar()` returning `"AAAAAA"` and `name1()` returning `"Name1"` plus `main()`; integration is to create one set of string relocations whose addends must be read correctly. Risk/study: equal `"AAAAAA"` literals in both files intentionally create merge pressure.
