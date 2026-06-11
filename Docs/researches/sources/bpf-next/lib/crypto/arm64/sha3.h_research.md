# Research: sources/bpf-next/lib/crypto/arm64/sha3.h

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/sha3.h`
- Purpose: arm64 SHA-3 dispatch wrapper.
- Important symbols/config: static key `have_sha3`; `sha3_absorb_blocks()` and `sha3_keccakf()` select CE or generic; `sha3_mod_init_arch()` probes `SHA3`.
- Dependencies: SIMD helpers and generic SHA-3 helpers.
- Integration role: exposes both absorb and permutation acceleration behind the generic SHA-3 API.
- Risks: `sha3_keccakf()` relies on the convention that running `sha3_ce_transform()` on one zero block yields a plain Keccak-f permutation; that contract is encoded only in comments and the implementation pattern.
- Study notes: this is one of the few wrappers where the same backend entry point is repurposed for both absorb and standalone permutation.
