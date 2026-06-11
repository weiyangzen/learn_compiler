# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrpmmp_sft.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrpmmp_sft.s`
- Purpose/integration: Shift-modified variant of `rrpmmp`, adding per-result `ASR`/`ASL` modes to the dual packed outputs. It verifies that arithmetic/logic shifting composes correctly with the packed-lane paired operators.
- Notables/risks/study notes: This is one of the higher-risk ALU files because each line combines packed arithmetic polarity, dual destinations, and a shift mode. Study the opcode suffixes carefully: the expected values encode not just add/sub lane math but also post-operation shift direction.
