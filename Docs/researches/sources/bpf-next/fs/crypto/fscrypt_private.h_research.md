# Research: sources/bpf-next/fs/crypto/fscrypt_private.h

Source group: `group-003558-c579cd41dcdf`
Grouped report: `Docs/researches/groups/group-003558-c579cd41dcdf_research.md`

## `sources/bpf-next/fs/crypto/fscrypt_private.h`
- Purpose: internal fscrypt contract header. Defines on-disk context layouts, in-memory inode/master-key state, HKDF context IDs, mode metadata, and cross-file helper APIs used by the fscrypt implementation.
- Important structures: `fscrypt_context_v1/v2` and `union fscrypt_context` model per-inode persisted encryption metadata; `union fscrypt_policy` abstracts v1/v2 policies; `fscrypt_inode_info` is the per-inode unlocked state; `fscrypt_master_key` / `fscrypt_master_key_secret` represent filesystem-level keyring entries and their lifetime/state machine.
- Important constants/config: key size limits (`FSCRYPT_MIN_KEY_SIZE`, `FSCRYPT_MAX_*`), `FSCRYPT_CRYPTOAPI_MASK` excludes problematic async/offload Crypto API drivers, `FSCRYPT_MODE_MAX` syncs internal mode tables to UAPI, HKDF context bytes partition derived-key domains.
- Key helpers: `fscrypt_context_size/is_valid/nonce`, `fscrypt_policy_size`, mode/flag accessors, data-unit helpers, `fscrypt_require_key()`, inline-crypto feature stubs selected by `CONFIG_FS_ENCRYPTION_INLINE_CRYPT`.
- Dependencies: Linux fscrypt UAPI, SHA-512/HMAC support, SipHash, blk-crypto, inode/superblock types, SMP memory-order primitives. Many declarations are consumed by `hkdf.c`, `keyring.c`, `keysetup*.c`, `inline_crypt.c`, `hooks.c`, `policy.c`.
- Integration role: centralizes ABI-sensitive layout rules and synchronization assumptions so all fscrypt compilation units share the same policy/context semantics and key lifetime model.
- Risks/study notes: layout sizes are hard-checked with `BUILD_BUG_ON`; `BUG()`/`WARN_ON_ONCE()` paths assume callers validated versions first; master-key and prepared-key publication uses acquire/release ordering and is easy to misuse if extended.
