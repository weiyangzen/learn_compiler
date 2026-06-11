# Research: sources/bpf-next/lib/crypto/tests/ghash-testvecs.h

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/ghash-testvecs.h`
- Purpose: generated GHASH expected outputs for the generic hash-template tests.
- Important symbols: `hash_testvecs[]` with `{ data_len, digest }`, `hash_testvec_consolidated`, `ghash_allones_hashofhashes`.
- Dependencies: `GHASH_DIGEST_SIZE` from the included GHASH implementation context; generation comment points to `scripts/crypto/gen-hash-testvecs.py ghash`.
- Integration role: feeds `hash-test-template.h` in `ghash_kunit.c`, plus a GHASH-specific all-ones stress test.
- Risks: no source data is stored, only lengths and digests; consumers must regenerate identical input bytes from the shared seeded PRNG logic in `hash-test-template.h`.
- Study notes: `hash_testvec_consolidated` is the “hash of hashes” checksum over lengths `0..4096`, used to compress many per-length checks into one assertion.
