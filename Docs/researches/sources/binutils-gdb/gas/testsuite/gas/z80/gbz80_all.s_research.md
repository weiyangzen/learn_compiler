# Research: sources/binutils-gdb/gas/testsuite/gas/z80/gbz80_all.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/gbz80_all.s`
Purpose: exhaustive Game Boy Z80 opcode coverage. Important symbols/configuration: `.org 0`; enumerates GB-specific opcode set including `stop`, `ldi/ldd` aliases, `ldh`, `ldhl`, CB-prefixed rotate/bit/res/set matrix, and placeholder comments for unavailable opcodes. Dependencies/integration: validates GBZ80 backend mnemonic set distinct from full Z80. Risks/study: comments marking `;xx` and `nop ;CB prefix` indicate deliberate opcode gaps/aliases.
