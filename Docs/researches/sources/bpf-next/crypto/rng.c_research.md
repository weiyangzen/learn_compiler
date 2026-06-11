# Research: sources/bpf-next/crypto/rng.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/rng.c`
Purpose: core RNG frontend support plus default RNG lifetime management. Important symbols: `crypto_rng_reset()` optionally self-seeds via `get_random_bytes_wait()`, `crypto_alloc_rng()` allocates tfms of type RNG, and `crypto_get_default_rng()` lazily instantiates `"stdrng"` with reference counting. Dependencies: `crypto/internal/rng.h`, cryptouser/proc reporting, mutexes, and kernel randomness. Integration role: infrastructure for RNG algorithms and exported helper `__crypto_stdrng_get_bytes()`. Risks/study notes: the default RNG object persists until explicitly deleted and is guarded only by a mutex/refcount, so users of `crypto_del_default_rng()` must respect `-EBUSY`.
