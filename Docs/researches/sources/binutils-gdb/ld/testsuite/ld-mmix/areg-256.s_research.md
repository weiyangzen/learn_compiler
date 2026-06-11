# Research: sources/binutils-gdb/ld/testsuite/ld-mmix/areg-256.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mmix/areg-256.s`
Defines global register symbol `areg` as `$255+1`, intentionally beyond normal range. Purpose is error/boundary testing for symbolic registers. Risk is invalid register allocation.
