# Research: sources/bpf-next/crypto/simd.c

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/simd.c`
- Purpose: shared helper for wrapping internal SIMD-capable AEAD implementations with an async compatibility layer that falls back to `cryptd` when SIMD cannot be used safely.
- Important symbols/config: `simd_aead_alg`, `simd_aead_ctx`, wrapper ops `{setkey,setauthsize,encrypt,decrypt}`, lifecycle hooks `{simd_aead_init,simd_aead_exit}`, and public helpers `simd_register_aeads_compat()` / `simd_unregister_aeads()`; wrappers are always registered with `CRYPTO_ALG_ASYNC`.
- Dependencies/integration: depends on `cryptd`, AEAD internals, and `crypto_simd_usable()`/`in_atomic()`; compat registration expects internal algorithm names and driver names prefixed with `"__"`, then exposes wrapper names without that prefix.
- Risks/study notes: request handling copies the parent `aead_request` into a subrequest stored in request context, so reqsize calculation in `simd_aead_init()` is critical; registration is two-phase (internal algs first, wrappers second), and cleanup relies on `simd_unregister_aeads()` to unwind partial failure cleanly.
