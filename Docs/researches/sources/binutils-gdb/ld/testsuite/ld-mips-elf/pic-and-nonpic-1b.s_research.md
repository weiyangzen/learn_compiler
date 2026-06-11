# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1b.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1b.s`
Non-PIC entrypoint for the non-microMIPS `1a` testcase. It simply `jal`s the three functions to exercise linker interworking. Risk/study: call relocation rewriting across PIC/non-PIC and ISA boundaries.
