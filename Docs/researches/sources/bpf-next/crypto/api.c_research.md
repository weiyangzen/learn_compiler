# Research: sources/bpf-next/crypto/api.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/api.c`
- Purpose: core crypto framework plumbing for algorithm discovery, module loading, larval/probing state, transform allocation, lifecycle management, and some async-request helpers.
- Important symbols: global registry state is `crypto_alg_list`, `crypto_alg_sem`, and `crypto_chain`; larval flow centers on `crypto_larval_alloc()`, `crypto_larval_add()`, `crypto_larval_wait()`, and `crypto_larval_kill()`; allocation path is `crypto_alg_mod_lookup()` -> `__crypto_alloc_tfm*()` / `crypto_create_tfm_node()`.
- Dependencies/integration: tied to module refcounting (`try_module_get`/`module_put`), blocking notifiers, dynamic module autoload (`request_module("crypto-%s", ...)`), and algorithm type frontends via `struct crypto_type`.
- Risks: this file is concurrency-heavy and correctness relies on semaphores, reference counts, and larval completion ordering; `crypto_larval_wait()` has timeout and retry branches that can surface `-EAGAIN`, `-ETIMEDOUT`, `-ELIBBAD`, or FIPS/test-status filtering; callers must pair `crypto_mod_get/put` and `crypto_destroy_tfm()` correctly.
- Study notes: “larval” entries represent placeholder algorithms while a provider is being loaded/tested; FIPS/test gating is enforced during lookup, not just during algorithm registration.
