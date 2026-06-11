# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/ldxmov-1.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/ldxmov-1.s`
Tests `ld8.mov` relocatable load forms against symbols `foo#` and `bar#`, including addends, with `bar` defined later in `.data`. Integration is with IA-64 relocation generation for post-load symbol fixups and correct acceptance of `symbol# + const`. Risk is relocation-specific and cross-section-sensitive.
