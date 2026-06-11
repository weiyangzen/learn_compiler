# Research: sources/bpf-next/crypto/rsa-pkcs1pad.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/rsa-pkcs1pad.c`
Purpose: `pkcs1pad(rsa)` akcipher template for RSAES-PKCS1-v1_5 encryption/decryption padding. Important symbols: `pkcs1pad_encrypt()` constructs `0x02 || PS || 0x00 || M`, `pkcs1pad_decrypt_complete()` strips and validates the padded plaintext, and `pkcs1pad_{set_pub_key,set_priv_key}` delegate through `rsa_set_key()`. Dependencies: RSA child akcipher, random nonzero padding bytes from `get_random_u32_inclusive()`, scatterlists, and async request composition. Integration role: padding layer over raw RSA math. Risks/study notes: decryption validation is straightforward branchy parsing, not obviously hardened against side channels; output length handling is careful but padding failure returns generic `-EINVAL`.
