# Research: sources/bpf-next/include/crypto/internal/akcipher.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/akcipher.h`
Internal asymmetric cipher helper header for template instances and spawns around `akcipher_alg`. Important symbols are `akcipher_instance`, `crypto_akcipher_spawn`, request/tfm ctx DMA helpers, reqsize setters, and registration/grab functions. Risks are the usual instance-layout/container-of assumptions plus key-dependent `max_size`/reqsize usage; compare it with public `crypto/akcipher.h` when tracing RSA-style wrappers.
