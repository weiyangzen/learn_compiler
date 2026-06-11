# Research: sources/bpf-next/lib/crypto/sha3.c

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/sha3.c`
- Purpose: generic SHA-3 and SHAKE sponge implementation with optional arch overrides and FIPS self-test.
- Important symbols: `sha3_keccakf_one_round_generic()`, `sha3_keccakf_generic()`, `sha3_absorb_blocks_generic()`, `__sha3_update()`, `sha3_final()`, `shake_squeeze()`, `sha3_{224,256,384,512}()`, `shake{128,256}()`.
- Dependencies/integration: includes optional arch `sha3.h`; uses `crypto_xor`, endian helpers, and `fips.h`.
- Risks: state mutates across absorb and squeeze phases with `absorb_offset`/`squeeze_offset` invariants; endian conversions around `state.words` vs `state.native_words` are easy to misunderstand.
- Study notes: generic code exposes three extension points: block absorb, permutation, and one-shot fixed-output functions.
