# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-hilo-n64.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-hilo-n64.s`
Purpose: exhaustive n64 address-synthesis test using `%highest/%higher/%hi/%lo` plus `dsll32` and `daddu` to build 64-bit addresses and then use them in loads. Important symbols are `data_label`, `data_label2`, external/common/local symbols, and a wide range of addends; risk is carry propagation between relocation pieces and correct handling of 64-bit sign/zero extension.
