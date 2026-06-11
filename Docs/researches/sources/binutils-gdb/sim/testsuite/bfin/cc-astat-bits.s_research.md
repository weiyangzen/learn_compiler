# Research: sources/binutils-gdb/sim/testsuite/bfin/cc-astat-bits.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cc-astat-bits.s`
This file directly encodes the `CC <-> ASTAT bit` instruction family byte-by-byte, including reserved bits that the normal assembler syntax does not expose. `_do` recursively walks bit positions 31 down to 0, synthesizes before/after ASTAT values, emits the two-byte opcode, and checks the whole register image; bit 5 is skipped for the invalid `CC = CC` case. Its integration role is decoder and semantics coverage for obscure ASTAT-bit transfer operations, and the main risk is that it intentionally bypasses normal mnemonic-level safety.
