# Research: sources/binutils-gdb/gas/testsuite/gas/i386/keylocker.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/keylocker.s`
Purpose: positive 32-bit KEYLOCKER instruction coverage in both syntaxes. Important symbols/config: `_start`, `loadiwkey`, `encodekey128/256`, `aesenc*/aesdec*kl`, wide forms; integration role: verifies mnemonic recognition, operand order, and memory operand encoding for KEYLOCKER; risks/study notes: memory forms all use `126(%edx)` / `[edx+126]`, so operand-size legality is more important than addressing diversity.
