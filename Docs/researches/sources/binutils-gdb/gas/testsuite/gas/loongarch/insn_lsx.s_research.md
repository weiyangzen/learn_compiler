# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_lsx.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_lsx.s`
Purpose: broad LSX vector instruction coverage. Important symbols/config: `v*` mnemonics over the same families as LASX but for `$vr*` registers and 128-bit forms, plus some `vext2xv*` bridging to LASX space. Dependencies/integration: exercises vector extension parsing and immediate/lane forms for LSX. Risks/study notes: compare with LASX to understand width-specific opcode namespaces.
