# Research: sources/bpf-next/fs/crypto/crypto.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/crypto/crypto.c`
Purpose: core content-encryption/decryption machinery and fscrypt global initialization. Important symbols: bounce-page mempool management, `fscrypt_generate_iv()`, `fscrypt_crypt_data_unit()`, pagecache helpers (`fscrypt_encrypt_pagecache_blocks()`, `fscrypt_decrypt_pagecache_blocks()`), inplace block helpers, `fscrypt_initialize()`, and module init creating the decryption workqueue and inode-info slab cache. Dependencies include skcipher APIs, filesystem-provided `fscrypt_inode_info`, policy flags controlling IV derivation, and workqueue/mempool infrastructure. Integration role: central data-plane crypto engine for fscrypt-enabled filesystems; risks/study notes are policy-sensitive IV formats (`DIRECT_KEY`, `IV_INO_LBLK_*`), bounce-page pool requirement for certain callers, and hard alignment requirements on data-unit boundaries.
