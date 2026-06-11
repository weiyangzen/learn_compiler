# Research: sources/bpf-next/include/crypto/skcipher.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/skcipher.h`
Primary public symmetric-key cipher API for async `skcipher`, sync wrapper `crypto_sync_skcipher`, and linear `lskcipher`. It defines request layout, algorithm contracts (`skcipher_alg`, `lskcipher_alg`, common block/chunk/state properties), allocation/free, setkey, encrypt/decrypt/export/import, request allocation/callback/data setup, and many property accessors. This is a central crypto ABI; risks are request lifetime/zeroization, correct IV/state sizing, distinguishing async scatterlist vs linear interfaces, and respecting chunk/block semantics.
