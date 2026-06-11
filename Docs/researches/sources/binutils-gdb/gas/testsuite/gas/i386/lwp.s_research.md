# Research: sources/binutils-gdb/gas/testsuite/gas/i386/lwp.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/lwp.s`
Purpose: positive LWP instruction matrix for `llwpcb`, `slwpcb`, `lwpins`, and `lwpval` with register and memory forms. Important symbols/config: `_start`, varied base registers and displacements, immediate `0x12345678`; integration role: validates uncommon AMD LWP extensions and operand permutations; risks/study notes: register-order patterns are systematic, so this doubles as a decoder/encoder cross-check.
