# Research: sources/binutils-gdb/gas/testsuite/gas/kvx/kv4-1-insns-64.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/kvx/kv4-1-insns-64.s`
Purpose: auto-generated KVX `kv4-1` assembler coverage corpus for 64-bit forms. Important symbols/config: `.proc main`, `.global main`, `.align 8`, and a very broad sweep of scalar, memory, floating-point, system, and vector-adjacent mnemonics with edge immediates (`-64`, `-8589934592`, `536870911`, large displacements, relocation-like `.@`). Dependencies/integration: exercises the KVX GAS parser/encoder, bundle separator `;;`, register class syntax (`$r*`, `$a*`, special regs like `$pc`, `$ps`). Risks/study notes: this is not behavioral code; study it as an operand-format/encoding matrix, especially rare modifiers, conditional load/store forms, TLS-like immediates, and mixed register tuple syntax.
