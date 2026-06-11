# Research: sources/bpf-next/include/crypto/aead.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/aead.h`
Purpose: public AEAD transform/request API for authenticated encryption with associated data. Key symbols/config: `struct aead_request`, `struct aead_alg`, `struct crypto_aead`, sync wrapper `crypto_sync_aead`, key/authsize setters, request allocation and stack macros, and request setters for callback, crypt buffers, and associated-data length. Dependencies/integration: anchored in the generic crypto transform API and scatterlist-based I/O; comments define the source/destination layout contract and special IPsec IV duplication quirks. Risks/study notes: callers must size destination buffers for ciphertext plus tag on encrypt and handle `-EBADMSG` on decrypt; associated data is logically present in output layout even when not written out-of-place.
