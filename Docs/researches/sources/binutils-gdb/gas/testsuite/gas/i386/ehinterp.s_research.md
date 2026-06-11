# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ehinterp.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ehinterp.s`
Purpose: 64-bit ELF/CFI specimen for EH frame interpretation, including CET `endbr64`. It defines `dummy` with `.cfi_undefined rip` and an infinite jump, plus a normal `main` with frame setup, PLT call, and CFI state changes; integration role is unwind metadata correctness. Risk: hand-authored CFI and CET instruction coexistence can expose unwinder/parser issues.
