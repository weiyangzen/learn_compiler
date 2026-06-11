# Research: sources/bpf-next/crypto/drbg.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/drbg.c`
- Purpose: full SP800-90A DRBG framework registering multiple RNG algorithms: CTR-DRBG, Hash-DRBG, and HMAC-DRBG variants with and without prediction resistance.
- Important symbols/configuration: `drbg_cores[]` is the core registry of supported constructions and strengths; each backend exposes `update/generate/crypto_init/crypto_fini` through `drbg_state_ops`; `drbg_seed()`, `drbg_generate()`, and `drbg_instantiate()` implement the common state machine, reseed thresholds, test entropy injection, and optional Jitter RNG mixing.
- Dependencies/integration: uses kernel crypto RNG, shash, skcipher CTR mode, exported CTR DF helper, FIPS mode checks, and registers all variants as `"stdrng"` with differing driver names/priorities (`drbg_pr_*`, `drbg_nopr_*`).
- Risks/study notes: behavior changes significantly with `CONFIG_CRYPTO_FIPS`, `CONFIG_CRYPTO_DRBG_*`, `rng_is_initialized()`, and test-mode entropy; scratchpad sizing/layout differs by construction; priority ordering in `drbg_fill_array()` determines which stdrng wins; read one backend end-to-end first (CTR is the most stateful, HMAC the simplest).
