# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_byteunpack.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_byteunpack.s`
Purpose: tests `BYTEUNPACK` into register pairs, with and without `(R)`, from both `R1:0` and `R3:2` source tuples. Symbols/config: paired destinations `(Ra, Rb) = BYTEUNPACK ...` are the key feature, making lane extraction observable. Dependencies/integration: complementary inverse-style coverage to `bytepack`. Risks/study notes: good for tracing endianness/lane-order assumptions in the implementation.
