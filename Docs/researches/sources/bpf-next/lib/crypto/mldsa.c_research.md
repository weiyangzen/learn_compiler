# Research: sources/bpf-next/lib/crypto/mldsa.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mldsa.c`
- Purpose: ML-DSA signature verification implementation plus optional FIPS self-test.
- Important symbols/config: parameter table `mldsa_parameter_sets`, NTT constants `zetas_times_2_32`, arithmetic core `Zq_mult()`, `ntt()`, `invntt_and_mul_2_32()`, decoding helpers `decode_t1_elem()`, `decode_z()`, `decode_hint_vector()`, sampling `sample_in_ball()`, matrix expansion `rej_ntt_poly()`, `use_hint()`, `encode_w1()`, and exported `mldsa_verify()`.
- Dependencies/integration: uses SHAKE/SHA3, `crypto/mldsa.h`, `fips-mldsa.h`, slab allocation, and explicit workspace sizing keyed by parameter set. Verification reconstructs `c`, `mu`, `w'_1`, and compares `ctildeprime`.
- Risks/study notes: this is verify-only, not signing. The code deliberately trades memory for on-demand generation of matrix rows and decoded `t1`. Bounds and Montgomery-domain comments are essential for understanding correctness. Final compare uses plain `memcmp()`, which is fine for public verification results. FIPS self-test runs only for ML-DSA-65 and panics on failure.
