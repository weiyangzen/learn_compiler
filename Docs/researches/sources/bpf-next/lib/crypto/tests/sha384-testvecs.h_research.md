# Research: sources/bpf-next/lib/crypto/tests/sha384-testvecs.h

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/tests/sha384-testvecs.h`
- Purpose: generated SHA-384 digest and consolidated HMAC test vectors.
- Important symbols: `hash_testvecs[]`, `hash_testvec_consolidated`, `hmac_testvec_consolidated`; digests are 48 bytes via `SHA384_DIGEST_SIZE`.
- Dependencies/integration: included by `sha384_kunit.c`; used through `hash-test-template.h` after macro binding.
- Integration role: provides deterministic test coverage across tiny inputs, block-boundary-adjacent inputs, and larger sizes.
- Risks/study notes: same single-TU naming constraint as the other generated headers. Study the chosen lengths as a pattern reused across the SHA-2 family.
