# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/ppc64-atomic-inst.S

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/ppc64-atomic-inst.S`
Purpose: ppc64 atomic-instruction stepping testcase for classic `lwarx/stwcx.` and `ldarx/stdcx.` loops. `main` differs for ELFv1 vs ELFv2 entry-point conventions but always sets up stack memory, performs reservation loops, and returns 0. Integration role is single-step/disassembly correctness around reservation instructions. Risk/study note: the OPD/function-descriptor split is ABI-significant on ELFv1.
