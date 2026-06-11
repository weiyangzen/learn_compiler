# Research: sources/bpf-next/lib/crypto/tests/sha512-testvecs.h

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/tests/sha512-testvecs.h`
- Purpose: generated SHA-512 digest and HMAC test vectors.
- Important symbols: `hash_testvecs[]` with 64-byte digests, plus `hash_testvec_consolidated` and `hmac_testvec_consolidated`.
- Dependencies/integration: uses `SHA512_DIGEST_SIZE`; included by `sha512_kunit.c` for template-driven tests.
- Integration role: mirrors the SHA-256/384 structure, giving family-consistent coverage across boundary lengths and larger payloads.
- Risks/study notes: same generator/single-TU caveats apply. The explicit `511` and `513` lengths are useful for studying behavior around multi-block padding logic.
