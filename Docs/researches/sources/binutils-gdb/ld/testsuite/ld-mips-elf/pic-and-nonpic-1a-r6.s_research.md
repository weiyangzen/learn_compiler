# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1a-r6.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1a-r6.s`
MIPSr6 mixed PIC/non-PIC caller/callee set. `f1` does PIC-to-nonPIC `jal f3`; `f3` uses plain arithmetic instead of PIC prologue. Study r6 call handling and lack of delay-slot style differences.
