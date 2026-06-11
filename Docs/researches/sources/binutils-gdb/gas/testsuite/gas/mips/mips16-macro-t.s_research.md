# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-macro-t.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-macro-t.s`
Same macro surface as `mips16-macro-e.s`, but for `.t` forms. It checks that the assembler selects the `.t` encoding family consistently for arithmetic, branches, and `abs`; study note: the immediate set intentionally straddles thresholds like `32767/32768` and `-32768/-32769`.
