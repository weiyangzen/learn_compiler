# Research: sources/bpf-next/include/crypto/rng.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/rng.h`
Public RNG API defining `rng_alg`, `crypto_rng`, `crypto_stdrng_get_bytes()`, allocation/free, generate/reset/seedsize helpers, and FIPS-sensitive standard RNG selection. Integration role is the consumer and algorithm contract for RNGs. Main study points are `fips_enabled` behavior, the distinction between seeded RNGs and the special `krng`, and sleepability requirements.
