# Research: sources/bpf-next/lib/crypto/tests/sha256-testvecs.h

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/tests/sha256-testvecs.h`
- Purpose: generated SHA-256 test vector table for KUnit/template-based hash and HMAC validation.
- Important symbols: `hash_testvecs[]` maps `data_len` to 32-byte `digest`; lengths intentionally hit edge cases around SHA-256 block boundaries (`63/64/65`, `127/128/129`, multi-page-ish sizes like `4096`, `16384`). `hash_testvec_consolidated` and `hmac_testvec_consolidated` are compact aggregate oracles for broader template tests.
- Dependencies/integration: depends on `u8`, `size_t`, and `SHA256_DIGEST_SIZE`; included by `sha256_kunit.c`, which feeds these symbols into `hash-test-template.h`.
- Risks/study notes: symbols are generic (`hash_testvecs`, `hash_testvec_consolidated`), so the header is meant for single-TU inclusion only. Because it is generated, correctness hinges on the generator script and regeneration discipline if vector policy changes.
