# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-jalx-addend-0.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-jalx-addend-0.s`
`jal` to `bar0+4`, `bar1-2`, `bar2-4`, `bar3+2`; intended-valid/interesting addends around alignment. Role is addend-sensitive branch target testing. Study which offsets preserve alignment semantics.
