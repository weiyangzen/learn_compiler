# Research: sources/binutils-gdb/gas/testsuite/gas/i386/rex-bad.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/rex-bad.s`
Negative REX test using suspicious `rex.w/r/b/x` prefixes plus high-8 registers and explicit `.insn rex` encodings; `_start` anchors the sequence; role is validating illegal REX combinations, especially `AH/CH` with REX present; risk is over-accepting legacy high-byte registers.
