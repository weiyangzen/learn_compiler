# Research: sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-5.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-5.s`
MIPS16 local-branch coverage to a non-MIPS16 target using `b`, `beqz`, and `bteqz`. The important configuration is `.set nomips16` for `foo` then `.set mips16` for `bar`, stressing interworking branch generation.
