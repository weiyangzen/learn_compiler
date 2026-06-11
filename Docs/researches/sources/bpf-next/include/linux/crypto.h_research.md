# Research: sources/bpf-next/include/linux/crypto.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/crypto.h`
Foundational kernel crypto API header: algorithm type/flag taxonomy, `crypto_alg`, `crypto_tfm`, async request/completion model, and the single-block `cipher_alg` contract. It integrates algorithm registration, transform allocation, fallback policy, alignment semantics, and async completion; the critical study areas are flag meaning (`ASYNC`, `NEED_FALLBACK`, `ALLOCATES_MEMORY`, etc.), buffer-alignment guarantees, and request/TFM lifetime rules.
