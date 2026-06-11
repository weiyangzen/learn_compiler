# Research: sources/bpf-next/include/crypto/chacha20poly1305.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/chacha20poly1305.h`
Purpose: one-shot and scatterlist-in-place ChaCha20-Poly1305/XChaCha20-Poly1305 AEAD helper API. Key symbols/config: nonce/key/tag sizes and encrypt/decrypt prototypes for raw buffers and SG in-place operations. Dependencies/integration: depends on scatterlists and is a higher-level construction over ChaCha20 and Poly1305. Risks/study notes: decrypt helpers return `bool` rather than errno, so failure is authentication failure only at this level; buffer lengths include ciphertext plus tag conventions that callers must know from implementation docs elsewhere.
