# Research: sources/bpf-next/crypto/ccm.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/ccm.c`
- Large CCM implementation plus related templates `cbcmac`, `ccm_base`, `ccm`, and `rfc4309`. Core AEAD flow is `crypto_ccm_auth()` for CBC-MAC formatting and hashing, CTR-mode encryption/decryption in `crypto_ccm_encrypt()`/`decrypt()`, RFC4309 nonce/AAD adaptation in the wrapper child, and a local `cbcmac` shash built on top of a block cipher.
- Integration role is the standard CCM AEAD stack for generic ciphers and the IPsec-specific RFC4309 profile. Risks/study notes: IV format validation (`1 <= L' <= 7`), MAC input padding and associated-data length encoding are subtle, `req->iv` is modified in-place during CCM setup, and several templates enforce child-name compatibility by string inspection.
