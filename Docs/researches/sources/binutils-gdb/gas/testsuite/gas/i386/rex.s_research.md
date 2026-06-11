# Research: sources/binutils-gdb/gas/testsuite/gas/i386/rex.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/rex.s`
Positive REX corpus for `fxsave`, `add`, `nop`, explicit bytes, and standalone prefix-family spellings like `rex.WRXB`; role is parser/encoder coverage for REX modifiers and their attachment rules; study note: the trailing lone `rex` specifically checks that a previous REX token does not bleed into padding or the next instruction.
