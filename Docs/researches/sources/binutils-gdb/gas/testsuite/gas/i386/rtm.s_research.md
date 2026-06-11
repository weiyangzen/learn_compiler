# Research: sources/binutils-gdb/gas/testsuite/gas/i386/rtm.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/rtm.s`
Covers RTM instructions `xabort`, `xbegin`, `xend`, and `xtest`, including numeric local labels `1:`/`2:`; role is transactional-memory opcode coverage plus label-relative branch encoding; risk is target displacement handling in `xbegin`.
