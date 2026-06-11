# Research: sources/bpf-next/lib/crypto/sparc/sha1_asm.S

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/sparc/sha1_asm.S`
- Purpose: SPARC64 SHA-1 compression routine using the `SHA1` opcode sequence.
- Important symbols: single exported entry `sha1_sparc64_transform`.
- Dependencies/integration: called through `sha1_blocks()` in the SPARC header; uses aligned and unaligned input paths via `alignaddr`/`faligndata`.
- Risks: correctness depends on VIS register conventions and the unaligned path reconstructing block words exactly; only full blocks are supported.
- Study notes: the transform loads the digest into FP regs once, loops over blocks, then stores it back at the end.
