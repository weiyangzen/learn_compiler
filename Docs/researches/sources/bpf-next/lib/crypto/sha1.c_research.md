# Research: sources/bpf-next/lib/crypto/sha1.c

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/sha1.c`
- Purpose: generic SHA-1 and HMAC-SHA1 library implementation with optional arch block override and FIPS self-test.
- Important symbols: `sha1_block_generic()`, `sha1_blocks_generic()`, `sha1_init/update/final()`, one-shot `sha1()`, HMAC prepare/init/final helpers, and `sha1_mod_init()`.
- Dependencies/integration: pulls in `crypto/sha1.h`, `crypto/hmac.h`, unaligned access helpers, optional arch `sha1.h`, and `fips.h`; exports GPL symbols for library consumers.
- Risks: macro-heavy round code is performance-tuned and architecture-sensitive; finalization writes length via type-punned `__be64 *`; HMAC outer-final path depends on exact padding construction.
- Study notes: the arch hook replaces only `sha1_blocks`; buffering, padding, zeroization, and FIPS validation remain centralized here.
