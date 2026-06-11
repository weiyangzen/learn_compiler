# Research: sources/bpf-next/crypto/authenc.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/authenc.c`
- Defines the `authenc` AEAD template used by IPsec-style “authenticate then encrypt” composition over an `ahash` plus `skcipher`. Core pieces are `crypto_authenc_extractkeys()` for RTA-encoded split keys, `crypto_authenc_setkey()`, `crypto_authenc_encrypt()`/`decrypt()`, request-private tail layout via `authenc_instance_ctx.reqoff`, and template construction in `crypto_authenc_create()`.
- Integration is through the Crypto API template registry; instances are named `authenc(<auth>,<enc>)` and inherit sizes/priority from children. Risks/study notes: integrity is verified before decryption tail processing, the code carefully suppresses duplicate completion on async callbacks, and key parsing is strict about netlink attribute sizing/alignment to avoid ambiguous layout bugs.
