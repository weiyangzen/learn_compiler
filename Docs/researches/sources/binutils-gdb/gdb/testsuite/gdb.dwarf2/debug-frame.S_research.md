# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/debug-frame.S

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/debug-frame.S`
Purpose: hand-written x86-64 code intentionally lacking `.cfi` directives so a companion DWARF assembler file can supply `.debug_frame`. It creates a controlled call chain `main -> caller -> callee`, with register saves/restores performed in different ways.
Important symbols/configuration: many exported landmarks (`main_after_push_rbp`, `caller_call_callee`, `callee_body`, `*_len`) and deliberate clobber/save patterns for `%r12`, `%r13`, `%r14`. Dependencies/integration: GDB frame-unwinding tests can probe exact PCs and verify register recovery from external frame info. Risks/study notes: instruction order is the contract; any code change invalidates companion frame descriptions.
