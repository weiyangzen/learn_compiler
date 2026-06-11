# Research: sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-2.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-2.s`
Local-branch test from non-microMIPS code to a microMIPS-local `foo`, using `b`, `bne`, `bgezal`, and `bltzal`. The main integration concern is how GAS chooses interlinking/relocations for local cross-mode targets.
