# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrppmm_sft_x.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrppmm_sft_x.s`
- Purpose/integration: `rrppmm` plus both shift and `CO` modifiers, i.e. the most feature-rich symmetric packed paired-result ALU form in this batch. It is a decode/semantics regression for stacked packed modifiers.
- Notables/risks/study notes: The main risk is incorrect precedence among packed arithmetic, carry-out behavior, and shift direction, especially when both results are derived in the same instruction. `ASTAT` reset and repeated reinitialization make this a clean architectural test.
