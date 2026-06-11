# Research: sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel-got-n32.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel-got-n32.s`
Large N32 GOT-relocation corpus covering `la`, `lw`, `ulw`, calls, local/global data, local/global functions, and filled delay slots that also carry relocations. It is an integration-heavy test for GOT, GP-relative, and call relocation emission under N32; the study note is that section-local labels (`.Lfn`) and globals are deliberately mixed to exercise symbol-class differences.
