# Research: sources/binutils-gdb/gas/testsuite/gas/i386/xsaves.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/xsaves.s`
32-bit XSAVES/XRSTORS coverage mirroring the 64-bit file but using 32-bit addressing and unsuffixed mnemonics. `_start` plus syntax switch are the only structure, and the file exists to ensure GAS recognizes the supervisor-state forms in 32-bit mode. Risk is low and focused.
