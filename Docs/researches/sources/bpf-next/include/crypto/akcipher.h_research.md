# Research: sources/bpf-next/include/crypto/akcipher.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/akcipher.h`
Purpose: public-key encryption/decryption transform and request API. Key symbols/config: `struct akcipher_request`, `struct crypto_akcipher`, `struct akcipher_alg`, request alloc/free/callback/set_crypt helpers, max-size query, sync helper prototypes, and public/private key setters. Dependencies/integration: layered on the generic async crypto API with scatterlist I/O. Risks/study notes: `dst_len` is both input capacity and output/result-size channel, including on error for insufficient space; callers must set keys before `crypto_akcipher_maxsize()`.
