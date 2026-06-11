# Research: sources/bpf-next/crypto/mldsa.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/mldsa.c`
Purpose: `crypto_sig` wrapper exposing ML-DSA verification-only algorithms at three strengths. Important symbols: `crypto_mldsa_ctx` stores the public key and selected `enum mldsa_alg`; `crypto_mldsa_verify()` delegates to `mldsa_verify()`; `sign()` and `set_priv_key()` intentionally return `-EOPNOTSUPP`. Dependencies: `crypto/mldsa.h` size constants and verifier, plus signature frontend registration. Integration role: registers `mldsa44`, `mldsa65`, and `mldsa87` as high-priority library-backed signature verifiers. Risks/study notes: only public-key verification is implemented; key-size dispatch is strength-dependent and guarded with `WARN_ON_ONCE()` for impossible states.
