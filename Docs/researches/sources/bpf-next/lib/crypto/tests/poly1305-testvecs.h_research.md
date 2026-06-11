# Research: sources/bpf-next/lib/crypto/tests/poly1305-testvecs.h

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/poly1305-testvecs.h`
- Purpose: generated Poly1305 per-length MACs and special consolidated constants.
- Important symbols: `hash_testvecs[]`, `hash_testvec_consolidated`, `poly1305_allones_macofmacs`.
- Dependencies: `POLY1305_DIGEST_SIZE`; produced by `gen-hash-testvecs.py poly1305`.
- Integration role: drives template tests in `poly1305_kunit.c` and supports the suite’s all-ones cumulative stress case.
- Risks: these vectors present Poly1305 as a fixed-key “hash” only because the suite seeds a synthetic key; they are not standard standalone Poly1305 test vectors.
- Study notes: the special `poly1305_allones_macofmacs` constant exists to catch rare accumulator-overflow/reduction issues that simple per-message vectors might miss.
