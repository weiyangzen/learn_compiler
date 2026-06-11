# Research: sources/binutils-gdb/gas/testsuite/gas/i386/secidx.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/secidx.s`
Tests section-index relocations using `@secidx16` and `.secidx` across `.text`, `.data`, and `.rdata`; labels like `pre04`, `sam04`, `nex04`, and `ext24` are positioned deliberately with ASCII fillers; role is COFF/PE-style section-index relocation generation; risk is section-order sensitivity and 16-bit truncation.
