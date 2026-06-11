# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-bp-sp-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-bp-sp-2.s`
Purpose: more realistic SCFI testcase for switching to FP-based CFA after several pushes and local stack allocation. Symbols/config: `foo`; saves `%r14/%r13/%r12/%rbp/%rbx`, allocates locals, sets `%rbp=%rsp`, then unwinds with careful `.cfi_def_cfa_offset` updates. Dependencies/integration: SCFI must recover correct CFA when switching back to SP tracking after pops. Risks/study: very useful real-prologue model.
