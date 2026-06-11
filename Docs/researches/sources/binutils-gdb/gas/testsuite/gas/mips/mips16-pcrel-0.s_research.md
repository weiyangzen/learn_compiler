# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-0.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-0.s`
Tests MIPS16 PC-relative `la`/`lw` synthesis around boundary offsets from `.` using 32-bit forms. Key configuration is `.set mips16`; the chosen offsets probe small-range limits (`0x3fc/0x400`, `0x7fff/0x8000`, `-0x8000/-0x8001`). Risk is incorrect relaxation or relocation choice right at range cutovers.
