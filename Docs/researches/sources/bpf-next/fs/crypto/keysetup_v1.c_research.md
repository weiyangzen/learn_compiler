# Research: sources/bpf-next/fs/crypto/keysetup_v1.c

Source group: `group-003558-c579cd41dcdf`
Grouped report: `Docs/researches/groups/group-003558-c579cd41dcdf_research.md`

## `sources/bpf-next/fs/crypto/keysetup_v1.c`
- Purpose: legacy compatibility for v1 policies: old AES-ECB-based KDF, process-subscribed keyrings, and shared direct-key table.
- Important symbols: `find_and_lock_process_key()`, `struct fscrypt_direct_key`, `fscrypt_put_direct_key()`, `fscrypt_setup_v1_file_key()`, `fscrypt_setup_v1_file_key_via_subscribed_keyrings()`.
- Behavior: looks up `logon` keys by descriptor-prefixed description, validates payload shape/size, and either uses the master key directly for `DIRECT_KEY` or derives a per-file key by AES-128-ECB encrypting master-key blocks with the file nonce as AES key.
- Direct-key caching: `fscrypt_direct_keys` hash table shares prepared transforms across inodes keyed by `(descriptor, mode, raw_key)`, with `crypto_memneq()` used to avoid timing leaks on raw-key comparison.
- Dependencies: AES helpers, keyrings user payload format (`struct fscrypt_key`), `fscrypt_prepare_key()` from `keysetup.c`, fscrypt v1 policy fields.
- Integration role: only reached for v1 policies, primarily as fallback when no filesystem-level master key exists and the old subscribed-keyring mechanism is used.
- Risks/study notes: comments explicitly call the v1 KDF reversible and non-extensible; this is compatibility code, not a model for new work. The descriptor-based cache intentionally avoids hashing raw key material but still stores raw key bytes in memory for comparisons.
