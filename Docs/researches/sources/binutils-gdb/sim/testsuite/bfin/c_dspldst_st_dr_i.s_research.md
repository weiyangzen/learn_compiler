# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_dr_i.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_dr_i.s`
- Purpose: stores full 32-bit D regs to fixed `I` addresses, then reloads them for verification.
- Key items: `[ I? ] = R?` and later `R? = [ I? ]`; the same locations are overwritten with several different source-register permutations.
- Integration/risk/study: baseline aligned store-path test; it does not cover pointer updates or partial-word merge behavior.
