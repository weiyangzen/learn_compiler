# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-callee-saved-fp-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-callee-saved-fp-1.s`
Purpose: positive SCFI synthesis testcase for callee-saved FP register saves/restores using `d` registers. Symbols/config: `foo` with explicit `.cfi_*`; saves x29/x30 and `d8..d15` via `str/stp`, then restores them. Dependencies/integration: SCFI should infer/validate CFI state transitions for FP callee-saves. Risks/study: strong reference for DWARF register numbers `72..79`.
