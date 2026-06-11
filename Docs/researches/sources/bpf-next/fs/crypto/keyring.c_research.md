# Research: sources/bpf-next/fs/crypto/keyring.c

Source group: `group-003558-c579cd41dcdf`
Grouped report: `Docs/researches/groups/group-003558-c579cd41dcdf_research.md`

## `sources/bpf-next/fs/crypto/keyring.c`
- Purpose: implements the filesystem-level master-key keyring and related ioctls for add/remove/status, including multi-user tracking for v2 keys.
- Important structures/functions: `struct fscrypt_keyring`, `fscrypt_put_master_key()`, `fscrypt_put_master_key_activeref()`, `fscrypt_find_master_key()`, `fscrypt_ioctl_add_key()`, `fscrypt_ioctl_remove_key*()`, `fscrypt_ioctl_get_key_status()`, `fscrypt_init_keyring()`.
- Key management model: `fscrypt_master_key` has “present / incompletely removed / absent” states, separate active vs structural refcounts, per-user claims via `mk_users`, and embedded per-mode prepared keys plus inode tracking for eviction on removal.
- Add path: validates user input or provisioning-key payload, optionally derives `sw_secret` for wrapped keys, initializes HKDF, computes v2 key identifier, then inserts or revives a key under `fscrypt_add_key_mutex`.
- Remove path: drops current/all-user claims, flips `mk_present` false, wipes secret, tries to evict decrypted inodes by syncing and pruning dentries, and reports informational removal flags instead of failing when work is partial.
- Dependencies: Linux keyrings, RCU/hashlist/refcounting, `fscrypt_derive_sw_secret`, HKDF helpers, prepared-key destruction from `keysetup.c`, VFS inode/dcache eviction.
- Integration role: authoritative source of master keys for v2 policies and optional test dummy key plumbing; `keysetup.c` consumes it to unlock inodes.
- Risks/study notes: removal is intentionally best-effort and may leave “incompletely removed” keys resident until busy inodes drain. Concurrency is subtle: lookups hold only structural refs, state changes are serialized with `mk_sem`, and release ordering is used when publishing `s_master_keys`.
