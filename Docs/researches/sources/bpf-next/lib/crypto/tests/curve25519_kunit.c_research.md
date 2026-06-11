# Research: sources/bpf-next/lib/crypto/tests/curve25519_kunit.c

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/curve25519_kunit.c`
- Purpose: KUnit coverage and micro-benchmark for `curve25519()` and `curve25519_generate_public()`.
- Important symbols: `struct curve25519_test_vector`, large `curve25519_test_vectors[]`, `test_curve25519()`, `test_curve25519_basepoint()`, `benchmark_curve25519()`, `curve25519_test_suite`.
- Dependencies: `<crypto/curve25519.h>` for API and key size, KUnit APIs, `ktime_get_ns()`, `get_random_bytes()`, `preempt_disable()/enable()`.
- Integration role: validates normal RFC/Wycheproof-style vectors, malformed/low-order inputs, and equivalence between public-key generation and scalar-multiplication by basepoint `{9}`.
- Risks: benchmark is synthetic and fixed-input; correctness expectations are entirely vector-driven; invalid cases rely on both boolean return and all-zero output semantics.
- Study notes: the file explicitly distinguishes malformed public keys (`valid = false`) from edge-case but acceptable inputs on the twist or `>= p`; that tells you what the kernel API treats as rejection vs accepted-but-unusual X25519 inputs.
