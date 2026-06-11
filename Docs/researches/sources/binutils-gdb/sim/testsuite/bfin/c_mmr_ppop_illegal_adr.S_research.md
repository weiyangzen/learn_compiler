# Research: sources/binutils-gdb/sim/testsuite/bfin/c_mmr_ppop_illegal_adr.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_mmr_ppop_illegal_adr.S`
Tests recovery from an illegal raw halfword (`.dd 0xffff`) placed after stack operations involving single-register pops/pushes. The exception handler increments `RETX` by 2 and adjusts several registers, while post-checks verify stack contents survived and execution resumed after the illegal word. Integration-wise this is an exception/stack integrity test around privileged or malformed instruction streams.
