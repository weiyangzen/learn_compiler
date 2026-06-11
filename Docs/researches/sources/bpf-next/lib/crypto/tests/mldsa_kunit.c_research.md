# Research: sources/bpf-next/lib/crypto/tests/mldsa_kunit.c

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/mldsa_kunit.c`
- Purpose: KUnit verification, malformed-input, mutation, algorithm-reference, and benchmark coverage for ML-DSA verification.
- Important symbols/config: `params[]` per algorithm (`sig_len`, `pk_len`, `k`, `lambda`, `gamma1`, `beta`, `omega`), helpers `test_mldsa_z_range()`, `test_mldsa_bad_hints()`, `test_mldsa_mutation()`, reference math `decompose_ref()` / `use_hint_ref()`, `test_mldsa_use_hint()`, per-alg benchmarks.
- Dependencies: `<crypto/mldsa.h>`, KUnit, random helpers, unaligned access helpers, vectors header, exported `mldsa_use_hint()` namespace import.
- Integration role: verifies both API behavior (`-EBADMSG` vs `-EKEYREJECTED`) and exact conformance of `mldsa_use_hint()` to a FIPS-204-style reference translation.
- Risks: `test_mldsa_use_hint()` iterates `r` across all `Q=8380417` values for two `gamma2` variants and both `h` values, so it is very expensive; benchmarks are verify-only and do not disable preemption.
- Study notes: the suite is unusually semantic: it does not just flip bytes, it targets `z` coefficient range encoding and hint-vector monotonicity/overflow rules based on the signature wire format.
