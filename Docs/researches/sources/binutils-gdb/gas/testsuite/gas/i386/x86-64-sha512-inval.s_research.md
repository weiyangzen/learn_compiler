# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-sha512-inval.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-sha512-inval.s`
Purpose: rejects illegal SHA512 memory/address-size forms. Important items: `vsha512msg1/msg2/rnds2` using `(%ecx)` base. Integration role: address-size/form legality checks for SHA512 opcodes. Risks/study notes: tiny and specific to invalid 32-bit addressing in 64-bit mode.
