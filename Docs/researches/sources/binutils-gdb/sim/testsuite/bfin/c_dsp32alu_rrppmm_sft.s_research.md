# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrppmm_sft.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrppmm_sft.s`
- Purpose/integration: Shifted version of the `rrppmm` paired packed operators, adding `ASR`/`ASL` suffixes on the second result form. It validates combined packed arithmetic and shift postprocessing for symmetric lane ops.
- Notables/risks/study notes: The expected values are harder to read as whole words; lane-level interpretation is mandatory. Like the other `_sft` tests, this file is mostly about correct modifier composition rather than broad data diversity.
