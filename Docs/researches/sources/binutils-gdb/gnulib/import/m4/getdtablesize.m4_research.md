# Research: sources/binutils-gdb/gnulib/import/m4/getdtablesize.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/getdtablesize.m4`
Purpose: checks declaration/presence of `getdtablesize` and whether it tracks descriptor capacity sanely. Important outputs are `HAVE_GETDTABLESIZE`, `REPLACE_GETDTABLESIZE`; dependencies include unistd defaults, host detection, declaration checks, and a runtime test using `dup2`. Integration role: selects `lib/getdtablesize.c` when native behavior diverges from SUS/POSIX expectations. Risks/study notes: OpenVMS is explicitly treated as “limitation, not replacement”; Cygwin gets special pessimism.
