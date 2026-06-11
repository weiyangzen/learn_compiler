# Research: sources/bpf-next/lib/crypto/curve25519-fiat32.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/curve25519-fiat32.c`
- Purpose: 32-bit-optimized, fiat-crypto-derived Curve25519 scalar multiplication backend.
- Important symbols/config: field types `fe` and `fe_loose`; byte conversion `fe_frombytes()`/`fe_tobytes()`; arithmetic helpers `fe_add`, `fe_sub`, `fe_mul_*`, `fe_sq_*`, `fe_invert()`, `fe_cswap()`, `fe_mul121666()`; public entry `curve25519_generic()`.
- Dependencies/integration: uses `<crypto/curve25519.h>` for key size and secret clamping, `get_unaligned_le32()`, and `memzero_explicit()`. This is one candidate backend behind the higher-level `curve25519()` wrapper.
- Risks/study notes: generated arithmetic is dense and hard to audit line-by-line, but comments document limb bounds and proof lineage. The Montgomery ladder is constant-time via `fe_cswap()`, and many temporaries are scrubbed at exit.
