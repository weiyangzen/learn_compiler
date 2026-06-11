# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-pseudos-bad.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-pseudos-bad.s`
Purpose: negative tests for encoding-control pseudo-prefixes. Important items: illegal `{vex}/{vex3}/{rex}/{rex2}` on incompatible instructions, forbidden REX2 rows, and many control-transfer/system opcodes that must reject REX2. Integration role: pseudo-prefix legality checker. Risks/study notes: one of the best files for understanding GAS’s encoding-directive guardrails.
