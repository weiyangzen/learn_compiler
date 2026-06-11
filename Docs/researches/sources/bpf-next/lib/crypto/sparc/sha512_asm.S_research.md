# Research: sources/bpf-next/lib/crypto/sparc/sha512_asm.S

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/sparc/sha512_asm.S`
- Purpose: SPARC64 SHA-512 compression routine using the `SHA512` opcode.
- Important symbols: exported `sha512_sparc64_transform`.
- Dependencies/integration: called from `sha512_blocks()`; handles aligned and unaligned input via `alignaddr` and `faligndata`.
- Risks: larger 128-byte block path increases register pressure and makes the unaligned path more delicate; only full-block compression is implemented.
- Study notes: it is the SHA-512 analogue of the SHA-1/SHA-256 asm files, with wider state/message loads.
