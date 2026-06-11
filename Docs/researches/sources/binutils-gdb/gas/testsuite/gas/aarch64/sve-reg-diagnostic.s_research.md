# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-reg-diagnostic.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-reg-diagnostic.s`
Purpose: diagnostic test for symbol names that collide with register spellings via `.equ x0, 0`, `.equ s0, 0`, `.equ z0, 0`, etc. It checks when GAS should interpret tokens as registers, immediates, compatibility aliases, or plain expressions across instructions like `cmeq`, `ldr`, `mov`, `and`, `lsl`, `adr`, and `svc`. Risk/study note: this is about parser precedence and error quality; it documents many “compatibility” cases where vector/predicate-looking names are tolerated as constants.
