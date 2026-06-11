# Research: sources/bpf-next/crypto/ecc.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/ecc.c`
- Purpose: core big-integer and elliptic-curve arithmetic engine used by ECDH/ECDSA/EC-RDSA and curve helpers.
- Important symbols/configuration: exports curve lookup (`ecc_get_curve*()`), digit conversion, point allocation, multiprecision ops (`vli_*`), modular reduction strategies (`vli_mmod_*`), point multiplication/addition, key validation/generation, public-key derivation, and ECDH shared secret derivation; FIPS mode disables P-192 in `ecc_get_curve()`.
- Dependencies/integration: consumes curve constants from `ecc_curve_defs.h`, random bytes from `crypto_stdrng_get_bytes`/`get_random_bytes`, and is exported to higher-level signature/KPP implementations via `crypto/internal/ecc.h`.
- Risks/study notes: arithmetic is hand-rolled and highly curve-shape dependent; reduction path switches between NIST fast reductions, pseudo-Mersenne shortcuts, Barrett, and slow generic reduction based on curve metadata; `ecc_point_mult()` uses a Montgomery ladder/co-Z scheme with optional randomized `initial_z`; this file is the arithmetic center of the whole ECC subset.
