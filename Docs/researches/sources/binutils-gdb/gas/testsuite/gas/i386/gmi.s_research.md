# Research: sources/binutils-gdb/gas/testsuite/gas/i386/gmi.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/gmi.s`
- Purpose: smoke test for Zhaoxin GMI mnemonics.
- Important symbols/config: label `foo`; instructions `sm2`, `sm3`, `sm4`; aligned with `.p2align 4,0`.
- Dependencies/integration: ensures assembler opcode tables recognize these vendor-specific instructions.
- Risks/study notes: extremely narrow acceptance test; no operand or mode variation.
