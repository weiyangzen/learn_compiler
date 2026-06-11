# Research: sources/binutils-gdb/gold/testsuite/icf_sht_rel_addend_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_sht_rel_addend_test.sh`
Purpose: ensures ICF does not wrongly fold functions when relocation addends are encoded in `SHT_REL` text. `check()` compares `name1` and `name2` addresses in `icf_sht_rel_addend_test.stdout`; integration is a negative-fold regression test. Study note: this targets a linker internal detail, not visible C++ semantics.
