# Research: sources/bpf-next/fs/ubifs/crypto.c

Source group: `group-003675-d08147bdaa47`
Grouped report: `Docs/researches/groups/group-003675-d08147bdaa47_research.md`

## `sources/bpf-next/fs/ubifs/crypto.c`
Purpose: UBIFS glue to fscrypt. It exposes how UBIFS stores encryption context xattrs and how data nodes are encrypted/decrypted in place.

Important symbols/configuration:
- `ubifs_crypt_get_context()` / `ubifs_crypt_set_context()` map fscrypt context storage to UBIFS xattrs using `UBIFS_XATTR_NAME_ENCRYPTION_CONTEXT`.
- `ubifs_encrypt()` pads node payloads to `UBIFS_CIPHER_BLOCK_SIZE`, stores original compressed length in `dn->compr_size`, then encrypts in place.
- `ubifs_decrypt()` decrypts in place and restores logical compressed length from `compr_size`.
- `ubifs_crypt_operations` publishes the UBIFS fscrypt hooks, including `inode_info_offs` pointing at `struct ubifs_inode::i_crypt_info`.

Dependencies/integration:
- Depends on `ubifs_xattr_get/set()`, `ubifs_check_dir_empty()`, and fscrypt block helpers `fscrypt_encrypt_block_inplace()` / `fscrypt_decrypt_block_inplace()`.
- Integrates directly with `file.c`: read path decrypts before decompressing; write path must have compressed/plain payload ready before `ubifs_encrypt()`.

Risks:
- `compr_size` validation in `ubifs_decrypt()` is critical; bad values cause `-EINVAL` before decrypt output is trusted.
- Encryption works on the compressed payload length, not original file block length.
- Context creation is intentionally unlocked for new inodes; correctness relies on the inode still being unpublished.

Study notes:
- `out_len` in `ubifs_encrypt()` becomes padded cipher length; `out_len` in `ubifs_decrypt()` becomes restored compressed length.
- `legacy_key_prefix = "ubifs:"` matters for fscrypt key identification compatibility.
