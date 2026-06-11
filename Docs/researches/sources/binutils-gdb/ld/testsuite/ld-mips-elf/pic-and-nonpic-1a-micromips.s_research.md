# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1a-micromips.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1a-micromips.s`
Mixed PIC/non-PIC microMIPS testcase: `f1` enters PIC mode then temporarily uses `.option pic0` to `jal f3`; `f2` is normal PIC; `f3` switches to non-microMIPS. Integration is linker stub/ISA-mode bridging. Risk: mode changes and call target encoding.
