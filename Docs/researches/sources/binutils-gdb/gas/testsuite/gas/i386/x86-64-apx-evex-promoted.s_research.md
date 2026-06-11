# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-evex-promoted.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-evex-promoted.s`
Massive positive APX EVEX-promoted corpus spanning RAO-INT, BMI/BMI2, many `cmp*add` atomics, `crc32`, `enqcmd*`, `invept/invpcid/invvpid`, `kmov*`, `movbe`, `movdir*`, `movrs`, tile cfg/load/store variants, and `wrss*`, in both syntaxes; role is the main integration test for EVEX promotion plus APX EGPR addressing; risk is cross-feature interaction and preserving correct relocation/operand-size behavior.
