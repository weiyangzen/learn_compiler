# Research: sources/bpf-next/net/ceph/crypto.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/crypto.c`
- Purpose: implements Ceph key parsing, transform preparation, symmetric encryption/decryption, HMAC support, scatter-gather setup for kvmalloc/vmalloc buffers, and the kernel key type `ceph`.
- Important symbols and deps: key lifecycle via `ceph_crypto_key_prepare()/clone()/decode()/unarmor()/destroy()`, crypto operations via `ceph_crypt()`, `ceph_crypt_data_offset()`, `ceph_crypt_buflen()`, and `ceph_hmac_sha256()`, plus keyring hooks `ceph_key_preparse()` and `key_type_ceph`. Depends on kernel crypto APIs for AES-CBC and Kerberos AES256, Ceph armor/decode helpers, and key management.
- Integration, risks, study notes: security-sensitive areas include padding validation, explicit zeroization, `usage_slot` alignment with prepared KRB5 tfms, and `setup_sgtable()` page-walking for vmalloc/kvmalloc buffers. This file underlies CephX and mount secret handling, so it is a key bridge between wire/auth code and kernel crypto primitives.
