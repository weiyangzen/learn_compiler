# Research: sources/bpf-next/lib/crypto/mips/sha1.h

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mips/sha1.h`
- Purpose: MIPS Octeon-specific SHA-1 block compression override.
- Important symbols/config: `octeon_sha1_store_hash()`, `octeon_sha1_read_hash()`, `sha1_blocks()`. Uses Octeon COP2 hash/block registers.
- Dependencies/integration: selected instead of `sha1_blocks_generic()` when Octeon crypto hardware is available; depends on `<asm/octeon/crypto.h>` and `<asm/octeon/octeon.h>`.
- Risks/study notes: falls back directly to generic code when hardware is absent. State marshalling packs 5 SHA-1 words into 64-bit hardware slots, with a temporary union for the tail word.
