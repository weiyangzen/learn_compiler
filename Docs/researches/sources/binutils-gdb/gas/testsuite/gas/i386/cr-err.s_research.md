# Research: sources/binutils-gdb/gas/testsuite/gas/i386/cr-err.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/cr-err.s`
Purpose: negative test for illegal memory-style access to control/debug/test registers in multiple syntaxes. It intentionally uses parenthesized or bracketed forms like `(%cr0)` and `[cr0]`, which should not be valid operands. Integration role is diagnostic quality and register-token classification.
