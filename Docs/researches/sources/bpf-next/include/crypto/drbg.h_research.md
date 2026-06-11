# Research: sources/bpf-next/include/crypto/drbg.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/drbg.h`
Purpose: internal SP800-90A DRBG state, capability flags, and helper wrappers around the RNG API. Key symbols/config: `drbg_core`, `drbg_state_ops`, `drbg_state`, seed-state enum, limits helpers (`drbg_max_request_bytes()`, etc.), test wrappers, and type/strength flags (`DRBG_CTR`, `DRBG_HASH`, `DRBG_STRENGTH256`, etc.). Dependencies/integration: ties together crypto hash/skcipher/rng backends, FIPS state, entropy sources, workqueues, and internal DRBG strings. Risks/study notes: this is stateful and concurrency-sensitive (`drbg_mutex`), exposes both operational and test-only paths, and contains several size/limit helpers whose exact values enforce SP800-90A bounds or reduced kernel-friendly substitutes.
