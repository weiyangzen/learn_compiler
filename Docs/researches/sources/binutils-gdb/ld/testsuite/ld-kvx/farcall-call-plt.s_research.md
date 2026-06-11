# Research: sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-call-plt.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-call-plt.s`
Purpose: enormous `.skip` pushes `call foo` beyond PCREL27 range to the PLT stub. It verifies ld adds a long branch veneer to reach the PLT.
