## `sources/bpf-next/fs/crypto/fscrypt_private.h`
- Purpose: internal fscrypt contract header. Defines on-disk context layouts, in-memory inode/master-key state, HKDF context IDs, mode metadata, and cross-file helper APIs used by the fscrypt implementation.
- Important structures: `fscrypt_context_v1/v2` and `union fscrypt_context` model per-inode persisted encryption metadata; `union fscrypt_policy` abstracts v1/v2 policies; `fscrypt_inode_info` is the per-inode unlocked state; `fscrypt_master_key` / `fscrypt_master_key_secret` represent filesystem-level keyring entries and their lifetime/state machine.
- Important constants/config: key size limits (`FSCRYPT_MIN_KEY_SIZE`, `FSCRYPT_MAX_*`), `FSCRYPT_CRYPTOAPI_MASK` excludes problematic async/offload Crypto API drivers, `FSCRYPT_MODE_MAX` syncs internal mode tables to UAPI, HKDF context bytes partition derived-key domains.
- Key helpers: `fscrypt_context_size/is_valid/nonce`, `fscrypt_policy_size`, mode/flag accessors, data-unit helpers, `fscrypt_require_key()`, inline-crypto feature stubs selected by `CONFIG_FS_ENCRYPTION_INLINE_CRYPT`.
- Dependencies: Linux fscrypt UAPI, SHA-512/HMAC support, SipHash, blk-crypto, inode/superblock types, SMP memory-order primitives. Many declarations are consumed by `hkdf.c`, `keyring.c`, `keysetup*.c`, `inline_crypt.c`, `hooks.c`, `policy.c`.
- Integration role: centralizes ABI-sensitive layout rules and synchronization assumptions so all fscrypt compilation units share the same policy/context semantics and key lifetime model.
- Risks/study notes: layout sizes are hard-checked with `BUILD_BUG_ON`; `BUG()`/`WARN_ON_ONCE()` paths assume callers validated versions first; master-key and prepared-key publication uses acquire/release ordering and is easy to misuse if extended.

## `sources/bpf-next/fs/crypto/hkdf.c`
- Purpose: implements fscrypt’s HKDF-SHA512 extraction and expansion used to derive key identifiers and subkeys from master keys or hardware-derived software secrets.
- Important symbols: `HKDF_HASHLEN`, `fscrypt_init_hkdf()`, `fscrypt_hkdf_expand()`.
- Behavior: `fscrypt_init_hkdf()` performs HKDF-Extract with an all-zero default salt, prepares an `hmac_sha512_key`, and zeroizes the temporary PRK. `fscrypt_hkdf_expand()` prepends `"fscrypt\0"` plus a one-byte context to the caller-provided `info`, then emits RFC 5869-style chained blocks.
- Dependencies: HMAC-SHA512 helpers from the crypto layer and context IDs defined in `fscrypt_private.h`.
- Integration role: foundational KDF used by key addition (`keyring.c`), per-mode/per-file key derivation (`keysetup.c`), key identifiers, dirhash keys, inode hash keys, and hardware-wrapped key separation.
- Risks/study notes: `okmlen > 255 * HASHLEN` only warns rather than failing; callers must ensure output length limits and context uniqueness. Security depends on never reusing HKDF context/info combinations across purposes.

## `sources/bpf-next/fs/crypto/hooks.c`
- Purpose: VFS-facing fscrypt hooks for open, lookup, link, rename, setattr, setflags, readdir, and encrypted symlink handling.
- Important entry points: `fscrypt_file_open()`, `__fscrypt_prepare_link()`, `__fscrypt_prepare_rename()`, `__fscrypt_prepare_lookup()`, `fscrypt_prepare_lookup_partial()`, `fscrypt_prepare_symlink()`, `__fscrypt_encrypt_symlink()`, `fscrypt_get_symlink()`, `fscrypt_symlink_getattr()`.
- Behavior: enforces “same encryption policy within encrypted tree” via `fscrypt_has_permitted_context()`, sets dentry no-key state, requires keys when operations need plaintext access, and implements encrypted symlink size calculation, encryption, decryption/no-key presentation, and `i_link` caching.
- Dependencies: `fscrypt_require_key`, filename helpers (`fscrypt_setup_filename`, `fscrypt_fname_encrypt`, `fscrypt_fname_disk_to_usr`), inode policy/key state, VFS dentry/inode operations.
- Integration role: this is the operational boundary where fscrypt policy/key semantics are turned into concrete permission checks and pathname/symlink transformations visible to higher-level filesystems.
- Risks/study notes: symlink code has several historical format quirks (`len` prefix, counted NUL terminator). `fscrypt_get_symlink()` deliberately tolerates absent keys by presenting encoded names, so callers must not assume plaintext. `fscrypt_prepare_setflags()` only derives dirhash keys for v2 policies.

## `sources/bpf-next/fs/crypto/inline_crypt.c`
- Purpose: chooses and manages blk-crypto “inline encryption” instead of filesystem-layer crypto when supported.
- Important symbols: `fscrypt_select_encryption_impl()`, `fscrypt_prepare_inline_crypt_key()`, `fscrypt_destroy_inline_crypt_key()`, `fscrypt_derive_sw_secret()`, `fscrypt_set_bio_crypt_ctx()`, `fscrypt_mergeable_bio()`, `fscrypt_dio_supported()`, `fscrypt_limit_io_blocks()`.
- Behavior: checks mount/config prerequisites (`SB_INLINECRYPT`, regular-file only, supported blk mode, IV-policy constraints), builds `blk_crypto_config`, verifies all backing devices, starts key usage on each device, and publishes `prep_key->blk_key` with release semantics.
- Dependencies: blk-crypto API, superblock `s_cop->get_devices`, fscrypt policy flags, IV generation (`fscrypt_generate_iv()`), inode encryption info.
- Integration role: bridges fscrypt key/policy state into block-layer encryption contexts and DUN generation, enabling direct I/O and bio submission paths to use hardware/native inline crypto.
- Risks/study notes: `IV_INO_LBLK_32` has explicit exclusions for non-`PAGE_SIZE` block sizes and DUN wrap handling; device enumeration/startup failure leaves inline crypto disabled but returns no “fallback selected” state besides `ci_inlinecrypt`. Concurrency around prepared per-mode keys relies on acquire/release pairing.

## `sources/bpf-next/fs/crypto/keyring.c`
- Purpose: implements the filesystem-level master-key keyring and related ioctls for add/remove/status, including multi-user tracking for v2 keys.
- Important structures/functions: `struct fscrypt_keyring`, `fscrypt_put_master_key()`, `fscrypt_put_master_key_activeref()`, `fscrypt_find_master_key()`, `fscrypt_ioctl_add_key()`, `fscrypt_ioctl_remove_key*()`, `fscrypt_ioctl_get_key_status()`, `fscrypt_init_keyring()`.
- Key management model: `fscrypt_master_key` has “present / incompletely removed / absent” states, separate active vs structural refcounts, per-user claims via `mk_users`, and embedded per-mode prepared keys plus inode tracking for eviction on removal.
- Add path: validates user input or provisioning-key payload, optionally derives `sw_secret` for wrapped keys, initializes HKDF, computes v2 key identifier, then inserts or revives a key under `fscrypt_add_key_mutex`.
- Remove path: drops current/all-user claims, flips `mk_present` false, wipes secret, tries to evict decrypted inodes by syncing and pruning dentries, and reports informational removal flags instead of failing when work is partial.
- Dependencies: Linux keyrings, RCU/hashlist/refcounting, `fscrypt_derive_sw_secret`, HKDF helpers, prepared-key destruction from `keysetup.c`, VFS inode/dcache eviction.
- Integration role: authoritative source of master keys for v2 policies and optional test dummy key plumbing; `keysetup.c` consumes it to unlock inodes.
- Risks/study notes: removal is intentionally best-effort and may leave “incompletely removed” keys resident until busy inodes drain. Concurrency is subtle: lookups hold only structural refs, state changes are serialized with `mk_sem`, and release ordering is used when publishing `s_master_keys`.

## `sources/bpf-next/fs/crypto/keysetup.c`
- Purpose: maps policies to concrete cipher modes, prepares per-file or per-mode encryption keys, and populates/freezes per-inode `fscrypt_inode_info`.
- Important symbols: `fscrypt_modes[]`, `fscrypt_prepare_key()`, `fscrypt_destroy_prepared_key()`, `fscrypt_set_per_file_enc_key()`, `fscrypt_derive_dirhash_key()`, `fscrypt_hash_inode_number()`, `fscrypt_get_encryption_info()`, `fscrypt_prepare_new_inode()`, `fscrypt_put_encryption_info()`, `fscrypt_drop_inode()`.
- Mode table: defines friendly names, Crypto API names, key sizes, security strengths, IV sizes, and blk-crypto counterparts for all supported contents/filename modes.
- Key derivation flow: `setup_file_encryption_key()` finds the master key, validates key length against policy/mode, selects fs-layer vs inline implementation, then dispatches to v1 or v2 setup. V2 supports direct-key, `IV_INO_LBLK_64`, `IV_INO_LBLK_32`, or per-file HKDF-derived keys.
- Inode setup: `fscrypt_setup_encryption_info()` allocates `fscrypt_inode_info`, copies policy/nonce, computes `ci_data_unit_bits`, installs the struct with `cmpxchg_release`, and if backed by a master key links the inode into `mk_decrypted_inodes`.
- Dependencies: policy parsing/validation (`policy.c`), keyring lookup/lifetime (`keyring.c`), v1 fallback logic (`keysetup_v1.c`), inline crypto (`inline_crypt.c`), filesystem `s_cop->get_context/set_context`.
- Integration role: main “unlock inode” path used by open/lookup/create and by any code that needs per-inode crypto material or inheritance for new inodes.
- Risks/study notes: absent keys are normalized to success-without-key in `fscrypt_get_encryption_info()`, so callers must also check `fscrypt_has_encryption_key()`. The inode info install/link step is race-aware; extending it requires preserving the publication order and cleanup path in `put_crypt_info()`.

## `sources/bpf-next/fs/crypto/keysetup_v1.c`
- Purpose: legacy compatibility for v1 policies: old AES-ECB-based KDF, process-subscribed keyrings, and shared direct-key table.
- Important symbols: `find_and_lock_process_key()`, `struct fscrypt_direct_key`, `fscrypt_put_direct_key()`, `fscrypt_setup_v1_file_key()`, `fscrypt_setup_v1_file_key_via_subscribed_keyrings()`.
- Behavior: looks up `logon` keys by descriptor-prefixed description, validates payload shape/size, and either uses the master key directly for `DIRECT_KEY` or derives a per-file key by AES-128-ECB encrypting master-key blocks with the file nonce as AES key.
- Direct-key caching: `fscrypt_direct_keys` hash table shares prepared transforms across inodes keyed by `(descriptor, mode, raw_key)`, with `crypto_memneq()` used to avoid timing leaks on raw-key comparison.
- Dependencies: AES helpers, keyrings user payload format (`struct fscrypt_key`), `fscrypt_prepare_key()` from `keysetup.c`, fscrypt v1 policy fields.
- Integration role: only reached for v1 policies, primarily as fallback when no filesystem-level master key exists and the old subscribed-keyring mechanism is used.
- Risks/study notes: comments explicitly call the v1 KDF reversible and non-extensible; this is compatibility code, not a model for new work. The descriptor-based cache intentionally avoids hashing raw key material but still stores raw key bytes in memory for comparisons.

## `sources/bpf-next/fs/crypto/policy.c`
- Purpose: policy comparison, validation, context<->policy conversion, ioctls for set/get policy/nonce, inheritance checks, and test-dummy mount-option parsing.
- Important symbols: `fscrypt_policies_equal()`, `fscrypt_policy_to_key_spec()`, `fscrypt_supported_policy()`, `fscrypt_policy_from_context()`, `fscrypt_ioctl_set_policy()`, `fscrypt_ioctl_get_policy*()`, `fscrypt_has_permitted_context()`, `fscrypt_policy_to_inherit()`, `fscrypt_set_context()`, `fscrypt_parse_test_dummy_encryption()`.
- Validation logic: splits v1/v2 mode compatibility, restricts allowed flags, enforces mutual exclusion of `DIRECT_KEY` and `IV_INO_LBLK_*`, validates sub-block DUs, and checks fs capabilities such as stable/32-bit inode numbering for IV-inode policies.
- Context handling: `fscrypt_new_context()` serializes v1/v2 policies plus nonce into on-disk context structs; `fscrypt_policy_from_context()` reverses that after size/version checks.
- Policy setting: only on empty directories, after ownership/write checks; v2 requires `fscrypt_verify_key_added()`, while v1 emits a deprecation warning.
- Dependencies: `fscrypt_private.h` helpers, VFS mount/inode ops, keyring verification, filesystem callbacks `get_context/set_context/empty_dir/get_dummy_policy/has_stable_inodes`.
- Integration role: authoritative policy semantics layer used by both inode-unlock paths and VFS operations enforcing tree consistency.
- Risks/study notes: `fscrypt_supported_policy()` does not prove runtime Crypto API availability; that failure can still occur later in key setup. `fscrypt_has_permitted_context()` intentionally allows both sides having unrecognized policy only to preserve deletion capability.

## `sources/bpf-next/fs/d_path.c`
- Purpose: constructs pathname strings from dentries/mounts for kernel and syscall consumers, with lockless/RCU-friendly retry behavior under rename/mount races.
- Important symbols: `struct prepend_buffer`, `prepend_*` helpers, `prepend_path()`, `__d_path()`, `d_absolute_path()`, `d_path()`, `dynamic_dname()`, `dentry_path_raw()`, `SYSCALL_DEFINE2(getcwd, ...)`.
- Core algorithm: walks parent dentries backwards into a caller buffer using prepend semantics. Uses `rename_lock` and `mount_lock` sequence counters with retry, and `copy_from_kernel_nofault()` to survive transient mismatches between dentry name pointer and length during concurrent rename.
- Dependencies: dentry/path/mount internals, RCU, seqcount APIs, pathname root from `current->fs`, VFS custom `d_dname` operations.
- Integration role: shared path-rendering utility for procfs/debugging/syscalls and any kernel code that must format a stable textual path without globally blocking rename activity.
- Risks/study notes: output pointers can start mid-buffer; callers must use the returned pointer, not the original buffer base. Fault-tolerant copies may transiently fill `'x'` garbage until seqretry discards it. Return codes from `prepend_path()` distinguish absolute-root, detached mount, and “escaped” cases.

## `sources/bpf-next/fs/dax.c`
- Purpose: core filesystem DAX implementation for xarray-backed DAX entries, fault handling, direct I/O, writeback, truncate/unshare/zero helpers, and layout breakage around persistent memory mappings.
- Important structures/symbols: DAX entry encoding bits (`DAX_LOCKED`, `DAX_PMD`, `DAX_ZERO_PAGE`, `DAX_EMPTY`), wait-table machinery, `grab_mapping_entry()`, `dax_iomap_rw()`, `dax_iomap_fault()`, `dax_writeback_mapping_range()`, `dax_break_layout()`, `dax_zero_range()`, `dax_file_unshare()`, `dax_dedupe_file_range_compare()`.
- Entry model: DAX uses XArray value entries instead of pages. Entries may be empty, zero-page backed, PTE-sized, or PMD-sized, and are explicitly lockable with waitqueue-based wakeups keyed by mapping/index.
- Fault/I/O path: iomap-driven helpers resolve storage, optionally CoW/copy-around shared extents, insert PTE/PMD mappings, support synchronous faults requiring fsync-before-insert, and perform direct persistent-memory read/write without page cache.
- Writeback/layout: dirty/to-write tags are stored in the xarray; writeback write-protects mappings, flushes persistent memory, then clears marks. Layout-breaking scans for pinned pages, waits for idleness, then invalidates DAX entries.
- Folio handling: DAX reuses `struct folio` for physical backing and has custom shared-folio semantics (`mapping == NULL && share != 0`), plus compound-folio order reset/init logic for PMD-sized entries.
- Dependencies: xarray, iomap, mm fault APIs, DAX device direct-access operations, reverse mapping, page-table helpers, persistent-memory flush/copy primitives, tracepoints.
- Risks/study notes: concurrency is the dominant complexity: xarray entry locks, waitqueues, and PMD/PTE downgrade rules must stay consistent. Many helpers return xarray “internal entries” encoded as VM fault codes rather than `ERR_PTR`s. Shared/COW and hole/zero-page paths are highly stateful and worth tracing separately when studying behavior.
