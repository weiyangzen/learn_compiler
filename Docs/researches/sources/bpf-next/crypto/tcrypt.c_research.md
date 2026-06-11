# Research: sources/bpf-next/crypto/tcrypt.c

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/tcrypt.c`
- Purpose: kernel module for ad hoc crypto self-tests and speed benchmarks across hash, AEAD, and skcipher algorithms, including async and multibuffer paths.
- Important symbols/config: module params `alg`, `type`, `mask`, `mode`, `sec`, `num_mb`, `klen`; buffer helpers `testmgr_alloc_buf()` / `testmgr_free_buf()`; large families of benchmark drivers like `test_{aead,ahash,hash,skcipher,acipher,mb_*}_speed()`; `do_test()` maps numeric `mode` values to algorithm tests/benchmarks; module init runs via `late_initcall`.
- Dependencies/integration: uses the public crypto API, `crypto_wait` callbacks, page-backed scratch buffers, and templates from `"tcrypt.h"`; it is intentionally init-time only and usually returns `-EAGAIN` after finishing so the module does not stay loaded.
- Risks/study notes: control flow is intentionally sprawling and table-free, so mode maintenance is manual and error-prone; benchmarking is coarse (jiffies or `get_cycles()`), not rigorous profiling; `tcrypt_test()` special-cases FIPS-mode `-EINVAL`/`-ECANCELED`, and `num_mb` is forced to at least 1 before dispatch.
