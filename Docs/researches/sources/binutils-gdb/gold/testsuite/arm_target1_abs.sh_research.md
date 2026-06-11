# Research: sources/binutils-gdb/gold/testsuite/arm_target1_abs.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_target1_abs.sh`
Checks the `.text` contents after linking under `--target1-abs`, expecting absolute encoding of `foo = 0x8004`. It relies on `objdump`-style section dumps and tolerates endianness through regex alternation.
