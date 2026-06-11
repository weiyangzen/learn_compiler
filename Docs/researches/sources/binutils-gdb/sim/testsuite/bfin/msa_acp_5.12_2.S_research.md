# Research: sources/binutils-gdb/sim/testsuite/bfin/msa_acp_5.12_2.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/msa_acp_5.12_2.S`
- Purpose/integration: paired saturation regression for `A1 = A1(S), A0 = A0(S)` in one instruction.
- Key mechanics: builds mixed `A0`/`A1` states, performs simultaneous saturations, and checks combined flag outcomes including both zero and negative status.
- Risks/study notes: parallel status updates are the main risk; this file helps catch write-order or merge bugs in `ASTAT`.
