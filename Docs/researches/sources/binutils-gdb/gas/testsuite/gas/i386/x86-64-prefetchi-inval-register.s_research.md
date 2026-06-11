# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-prefetchi-inval-register.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-prefetchi-inval-register.s`
Purpose: ensures raw NOP encodings with `/7` and `/6` stay NOPs when not RIP-relative. Important items: `.insn 0x0f18/7, (%rcx)` and `/6`. Integration role: prefetchi instruction recognition boundary test. Risks/study notes: this is not using the mnemonic intentionally; it checks decode disambiguation.
