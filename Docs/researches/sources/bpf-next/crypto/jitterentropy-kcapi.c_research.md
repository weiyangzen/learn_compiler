# Research: sources/bpf-next/crypto/jitterentropy-kcapi.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/jitterentropy-kcapi.c`
- Purpose: kernel-crypto-API wrapper around the standalone jitterentropy collector. It exposes a registered RNG algorithm named `jitterentropy_rng`.
- Important symbols: allocator/free helpers (`jent_kvzalloc`, `jent_zalloc`, etc.) and timing/conditioning hooks (`jent_get_nstime`, `jent_hash_time`, `jent_read_random_block`) supply the platform interface expected by the standalone core; `jent_kcapi_init()` allocates `rand_data` with SHA3-256 conditioning; `jent_kcapi_random()` maps core return codes to kernel errors and escalates permanent failures to `panic()` in FIPS mode.
- Dependencies/integration: depends on SHA3, internal RNG registration, `jitterentropy.h`, mutex protection, and optional test-interface hooks. Module init runs `jent_entropy_init()` once as a startup validation before `crypto_register_rng()`.
- Risks/study notes: the split between this file and `jitterentropy.c` is important: this file is kernel adaptation and policy, while the entropy logic lives elsewhere. FIPS handling is severe by design: permanent health-test failure can panic the kernel.
