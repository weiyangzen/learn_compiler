# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl.s`
Baseline far-call test from `.text` to distant `.foo` function `bar`. It is the straightforward `CALL26` counterpart to `farcall-b.s`. Study note: usually expected to permit a veneer because calls may clobber interprocedural scratch regs.
