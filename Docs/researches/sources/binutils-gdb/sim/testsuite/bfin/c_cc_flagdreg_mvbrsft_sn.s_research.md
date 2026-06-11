# Research: sources/binutils-gdb/sim/testsuite/bfin/c_cc_flagdreg_mvbrsft_sn.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_flagdreg_mvbrsft_sn.s`
Purpose: Hazard regression extended with DAG/register moves (`I0`, `M0`, `P*`), bit operations, MACs, branches, and conditional moves. Key items: mixed general/pointer/index registers, `BITCLR`, `I0 += M0`, accumulator ops, and post-branch pointer checks. Integration role: high-coverage dependency test spanning many execution units. Risks/study notes: one of the most integration-heavy files in the group; failures likely indicate pipeline/control dependency bugs rather than one opcode.
