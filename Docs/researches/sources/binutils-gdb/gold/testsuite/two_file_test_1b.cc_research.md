# Research: sources/binutils-gdb/gold/testsuite/two_file_test_1b.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/two_file_test_1b.cc`
- Purpose: supplemental file for mixed PIC/non-PIC shared-library test, specifically direct-call-after-address-taken case.
- Symbols/config: `t16a()` calls `f10()`. Integration: ensures non-PIC direct call doesn’t accidentally route through a PIC PLT entry. Risk/study: tiny but targets a subtle codegen/linkage interaction.
