# Research: sources/bpf-next/lib/crypto/tests/sha3-testvecs.h

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/tests/sha3-testvecs.h`
- Purpose: generated vector header for SHA3-256 plus consolidated SHAKE128/SHAKE256 output checks.
- Important symbols: `hash_testvecs[]` for SHA3-256 only; `hash_testvec_consolidated`; `shake128_testvec_consolidated`; `shake256_testvec_consolidated`.
- Dependencies/integration: depends on `SHA3_256_DIGEST_SIZE`; consumed by `sha3_kunit.c` and likely by `hash-test-template.h` for the SHA3-256 subset.
- Integration role: supports exhaustive variable-length SHA3-256 tests and aggregate verification of many SHAKE outputs without storing every individual output.
- Risks/study notes: this header covers SHA3-256 vectors, not SHA3-224/384/512 one-shot cases; those are hardcoded separately in `sha3_kunit.c`. Boundary lengths again emphasize sponge rate transitions (`135/136` are not present here, but `63/64/65`, `127/128/129` still exercise common alignment edges).
