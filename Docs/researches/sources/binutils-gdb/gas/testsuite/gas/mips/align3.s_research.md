# Research: sources/binutils-gdb/gas/testsuite/gas/mips/align3.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/align3.s`
Data relocation/alignment test where `foo` and `bar` are both before `.align 2`, then offsets from `start` are emitted. It checks whether alignment after multiple labels preserves identical symbol values for `foo` and `bar`.
