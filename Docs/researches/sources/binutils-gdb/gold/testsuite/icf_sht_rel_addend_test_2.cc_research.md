# Research: sources/binutils-gdb/gold/testsuite/icf_sht_rel_addend_test_2.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_sht_rel_addend_test_2.cc`
Purpose: second half of the `SHT_REL` addend regression. It defines `foo()` returning `"AAAAAA"` and `name2()` returning `"Name2"`; integration is to look byte-similar enough that incorrect relocation-addend handling could collapse `name1` and `name2`. Study note: no `main()` is needed because linking with file 1 already drives the test.
