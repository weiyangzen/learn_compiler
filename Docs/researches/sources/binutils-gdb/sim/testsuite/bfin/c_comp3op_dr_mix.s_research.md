# Research: sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_mix.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_mix.s`
Purpose: mixes `+`, `-`, `&`, and `|` comp3ops in a single file to ensure opcode family selection stays correct across transitions. Symbols/config: early blocks use one source against many destinations; later micro-blocks show smaller sanity cases. Dependencies/integration: broader ALU smoke test that catches decoder confusion between comp3op subfamilies. Risks/study notes: because operations alternate type within a block, this is a good study file for instruction encoding contrasts.
