# Research: sources/bpf-next/fs/crypto/keysetup.c

Source group: `group-003558-c579cd41dcdf`
Grouped report: `Docs/researches/groups/group-003558-c579cd41dcdf_research.md`

## `sources/bpf-next/fs/crypto/keysetup.c`
- Purpose: maps policies to concrete cipher modes, prepares per-file or per-mode encryption keys, and populates/freezes per-inode `fscrypt_inode_info`.
- Important symbols: `fscrypt_modes[]`, `fscrypt_prepare_key()`, `fscrypt_destroy_prepared_key()`, `fscrypt_set_per_file_enc_key()`, `fscrypt_derive_dirhash_key()`, `fscrypt_hash_inode_number()`, `fscrypt_get_encryption_info()`, `fscrypt_prepare_new_inode()`, `fscrypt_put_encryption_info()`, `fscrypt_drop_inode()`.
- Mode table: defines friendly names, Crypto API names, key sizes, security strengths, IV sizes, and blk-crypto counterparts for all supported contents/filename modes.
- Key derivation flow: `setup_file_encryption_key()` finds the master key, validates key length against policy/mode, selects fs-layer vs inline implementation, then dispatches to v1 or v2 setup. V2 supports direct-key, `IV_INO_LBLK_64`, `IV_INO_LBLK_32`, or per-file HKDF-derived keys.
- Inode setup: `fscrypt_setup_encryption_info()` allocates `fscrypt_inode_info`, copies policy/nonce, computes `ci_data_unit_bits`, installs the struct with `cmpxchg_release`, and if backed by a master key links the inode into `mk_decrypted_inodes`.
- Dependencies: policy parsing/validation (`policy.c`), keyring lookup/lifetime (`keyring.c`), v1 fallback logic (`keysetup_v1.c`), inline crypto (`inline_crypt.c`), filesystem `s_cop->get_context/set_context`.
- Integration role: main “unlock inode” path used by open/lookup/create and by any code that needs per-inode crypto material or inheritance for new inodes.
- Risks/study notes: absent keys are normalized to success-without-key in `fscrypt_get_encryption_info()`, so callers must also check `fscrypt_has_encryption_key()`. The inode info install/link step is race-aware; extending it requires preserving the publication order and cleanup path in `put_crypt_info()`.
