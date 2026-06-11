# Research: sources/bpf-next/lib/crypto/sm3.c

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/sm3.c`
- Purpose: generic SM3 hash implementation with optional arch block override.
- Important symbols: `sm3_block_generic()`, `sm3_blocks_generic()`, `sm3_init/update/final()`, one-shot `sm3()`, and optional `sm3_mod_init()`.
- Dependencies/integration: includes `<crypto/sm3.h>`, optional arch `sm3.h`, unaligned helpers, and exports GPL symbols.
- Risks: compression is fully macro-unrolled and relies on a rolling 16-word schedule buffer; endian/padding logic mirrors SHA-family patterns and must stay exact.
- Study notes: the file is structurally parallel to the SHA implementations, which makes arch hook behavior easy to compare.
