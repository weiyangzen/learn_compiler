# Research: sources/bpf-next/include/crypto/internal/rng.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/rng.h`
Internal RNG registration/context helper header for `rng_alg`. It exposes register/unregister helpers, optional `crypto_del_default_rng()` based on config, and a direct `crypto_rng_set_entropy()` wrapper. Integration role is algorithm registration and internal entropy plumbing; study config-gated stubs because behavior differs when RNG support is not built.
