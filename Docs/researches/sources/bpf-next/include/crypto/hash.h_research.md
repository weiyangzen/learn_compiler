# Research: sources/bpf-next/include/crypto/hash.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/hash.h`
Purpose: the main kernel hash API, covering asynchronous hashes (`ahash`) and synchronous hashes (`shash`), their algorithm structs, requests, allocation helpers, and execution wrappers. Key symbols/config: `ahash_request`, `ahash_alg`, `shash_desc`, `shash_alg`, `crypto_ahash`, `crypto_shash`, request/descriptor stack macros, request flags for SG vs virtual input, and the many `crypto_{a,sh}hash_*` helpers for alloc, setkey, update/final, export/import, and callback setup. Dependencies/integration: tightly coupled to the generic crypto transform layer, scatterlists, async request framework, and slab allocation; also bridges shash-backed ahash implementations through `using_shash`. Risks/study notes: buffer sizing is split across digestsize/statesize/descsize/reqsize, async requests can be virtual-address or SG-backed, and stack helper macros may allocate large objects; callers must match sync vs async semantics carefully.
