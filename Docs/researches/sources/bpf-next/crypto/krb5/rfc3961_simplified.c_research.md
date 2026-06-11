# Research: sources/bpf-next/crypto/krb5/rfc3961_simplified.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/krb5/rfc3961_simplified.c`
- Purpose: implements the RFC 3961 “simplified profile” used by AES-SHA1 style Kerberos enctypes and reused for generic MIC/AEAD packaging. It covers n-fold, DK/PRF derivation, authenc key packaging, AEAD encrypt/decrypt, and MIC generation/verification.
- Important symbols: `crypto_shash_update_sg()` hashes scatterlists; `rfc3961_nfold()` and `rfc3961_calc_DK()` implement the RFC’s string-to-key derivation mechanics over repeated block-cipher encryption; `authenc_derive_encrypt_keys()` packages `Ki || Ke` behind `CRYPTO_AUTHENC_KEYA_PARAM`; `krb5_aead_encrypt()`/`decrypt()` and `rfc3961_get_mic()`/`verify_mic()` provide common buffer-format handlers.
- Dependencies/integration: depends on authenc AEADs, sync skcipher APIs, hash APIs, random bytes, scatterlists, and the Kerberos profile contract. RFC 3962 and parts of RFC 6803/RFC 8009 reuse these helpers.
- Risks/study notes: padding currently computes to zero in the visible code path, so supported enctypes appear to rely on ciphertext-stealing/block mode behavior rather than explicit padding here. The MIC verifier uses plain `memcmp()` rather than a constant-time compare, which is worth scrutinizing if this path is security-sensitive.
