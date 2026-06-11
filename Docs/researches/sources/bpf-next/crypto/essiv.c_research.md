# Research: sources/bpf-next/crypto/essiv.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/essiv.c`
- Purpose: template implementing ESSIV IV generation for both skcipher and authenc-style AEAD compositions by hashing the encryption key into an auxiliary block-cipher key.
- Important symbols/configuration: instance context stores spawned child and exact ESSIV/hash driver names; `essiv_*_setkey()` derive the ESSIV salt key by hashing either the raw skcipher key or the split authenc keys; `essiv_*_crypt()` encrypts the caller IV with `essiv_cipher` before delegating; `essiv_create()` supports `essiv(cipher,hash)` for lskcipher or AEAD, parsing the inner block-cipher name from the child algorithm name.
- Dependencies/integration: uses skcipher/aead template APIs, shash and single-block cipher APIs, `crypto_authenc_extractkeys()`, and scatterlist surgery to handle dm-crypt’s AEAD AAD layout.
- Risks/study notes: AEAD support is intentionally specialized to `authenc(...)` naming/behavior and copies or rebuilds associated data when src/dst differ; algorithm compatibility checks ensure hash digest size fits the ESSIV block cipher key range and IV size equals blocksize; this file is a good example of a crypto template that is partly semantic policy, not just pure mode composition.
