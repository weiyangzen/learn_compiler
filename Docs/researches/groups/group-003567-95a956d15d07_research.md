## `sources/bpf-next/fs/ext2/super.c`
- Purpose and integration: core ext2 superblock / mount lifecycle implementation. It owns fs_context parsing, `fill_super`, remount/reconfigure, freeze/unfreeze, sync, statfs, export/NFS hooks, inode cache setup, quota wiring, and module registration via `ext2_fs_type`.
- Important symbols/config: `ext2_error()` persists `EXT2_ERROR_FS` and enforces `errors=` policy; `ext2_param_spec[]` and `ext2_fs_context` define mount parsing; `ext2_fill_super()` validates on-disk geometry, feature bits, block size, inode size, group descriptors, DAX eligibility, counters, xattr cache, and root inode; `ext2_sops`, `ext2_export_ops`, and `ext2_context_ops` connect VFS operations. Behavior is heavily gated by `CONFIG_QUOTA`, `CONFIG_EXT2_FS_XATTR`, `CONFIG_EXT2_FS_POSIX_ACL`, and `CONFIG_FS_DAX`.
- Risks and study notes: lots of corruption handling and cleanup paths, so failure unwinding is important to trace. Mount defaults merge parsed options with on-disk defaults in `ext2_set_options()`, which matters for reproducing runtime behavior. `ext2_reconfigure()` explicitly refuses effective DAX toggling on remount and ext2 DAX is marked deprecated with a removal warning.

## `sources/bpf-next/fs/ext2/symlink.c`
- Purpose and integration: declares the inode operation tables for ext2 symlinks, splitting regular symlink handling from “fast symlink” handling.
- Important symbols/config: `ext2_symlink_inode_operations` uses `page_get_link`; `ext2_fast_symlink_inode_operations` uses `simple_get_link`; both share `ext2_getattr`, `ext2_setattr`, and `ext2_listxattr`.
- Risks and study notes: this file is intentionally thin; the key distinction is storage mode of symlink contents, while attribute and xattr behavior is unified. Study together with inode creation logic elsewhere to see when fast symlinks are selected.

## `sources/bpf-next/fs/ext2/trace.c`
- Purpose and integration: tracepoint definition unit for ext2; it instantiates the trace events declared in `trace.h`.
- Important symbols/config: `#define CREATE_TRACE_POINTS` before including `trace.h` is the standard kernel pattern for generating tracepoint objects.
- Risks and study notes: almost no logic here; the useful content is in the header macros and in call sites elsewhere that emit these events.

## `sources/bpf-next/fs/ext2/trace.h`
- Purpose and integration: declares ext2 direct-I/O trace events for observability around read/write begin/end and write endio completion.
- Important symbols/config: `DECLARE_EVENT_CLASS(ext2_dio_class)` captures device, inode, size, offset, request length, `ki_flags`, async/sync mode, and return value; `DEFINE_DIO_RW_EVENT(...)` expands concrete events; `TRACE_EVENT(ext2_dio_write_endio)` covers completion with a distinct payload.
- Risks and study notes: this is ABI-like for tracing userspace tools, so field names and printed semantics matter. It depends on `struct kiocb`, `struct iov_iter`, VFS helpers like `file_inode()`, and tracepoint infrastructure.

## `sources/bpf-next/fs/ext2/xattr.c`
- Purpose and integration: full ext2 extended attribute implementation, including on-disk block parsing, get/list/set/delete flows, block sharing by content hash, superblock feature enabling, and mbcache-backed deduplication.
- Important symbols/config: `ext2_xattr_get()`, `ext2_xattr_list()`, `ext2_xattr_set()`, `ext2_xattr_delete_inode()`, `ext2_xattr_set2()`, and cache helpers (`ext2_xattr_cache_insert/find`, `ext2_xattr_rehash`) are the main flow. `ext2_xattr_handler_map` and `ext2_xattr_handlers[]` connect namespace handlers. Locking centers on `EXT2_I(inode)->xattr_sem` plus buffer-head locks.
- Risks and study notes: this file manipulates packed on-disk layouts directly, so offset validation and refcount handling are the main correctness boundaries. Shared-EA block cloning/reuse is subtle: in-place updates happen only for exclusive blocks, otherwise blocks are cloned or deduplicated. Also note quota/block accounting and sync behavior during xattr updates.

## `sources/bpf-next/fs/ext2/xattr.h`
- Purpose and integration: public ext2 xattr on-disk format and API contract header.
- Important symbols/config: defines `struct ext2_xattr_header`, `struct ext2_xattr_entry`, namespace indexes, padding/rounding macros (`EXT2_XATTR_LEN`, `EXT2_XATTR_NEXT`, `EXT2_XATTR_SIZE`), cache API declarations, and handler exports. Under `#ifdef CONFIG_EXT2_FS_XATTR`, it exposes the real interfaces; otherwise it provides `-EOPNOTSUPP` stubs and `NULL` handler/list hooks.
- Risks and study notes: this header is the layout authority for xattr block parsing, so alignment macros are important for any ABI-sensitive reasoning. It also documents namespace numbers used by the handler files.

## `sources/bpf-next/fs/ext2/xattr_security.c`
- Purpose and integration: security namespace handler for ext2 xattrs and inode security-label initialization hook.
- Important symbols/config: `ext2_xattr_security_get/set()` forward to generic ext2 xattr operations with `EXT2_XATTR_INDEX_SECURITY`; `ext2_init_security()` delegates to LSM via `security_inode_init_security()` and uses `ext2_initxattrs()` callback to materialize returned labels.
- Risks and study notes: behavior is compiled only when `CONFIG_EXT2_FS_SECURITY` is enabled by the header wiring. The initialization path is important because label creation is not just ad hoc xattr setting; it participates in inode creation policy.

## `sources/bpf-next/fs/ext2/xattr_trusted.c`
- Purpose and integration: trusted namespace xattr handler for ext2.
- Important symbols/config: `ext2_xattr_trusted_list()` exposes names only to `CAP_SYS_ADMIN`; get/set forward through `EXT2_XATTR_INDEX_TRUSTED`; `ext2_xattr_trusted_handler` binds prefix, list predicate, and operations.
- Risks and study notes: authorization for trusted xattrs is intentionally namespace-specific here, not inside the core xattr engine. Study with `ext2_xattr_prefix()` in `xattr.c` to see how list visibility is filtered.

## `sources/bpf-next/fs/ext2/xattr_user.c`
- Purpose and integration: user namespace xattr handler for ext2.
- Important symbols/config: listing and get/set are gated by mount option `XATTR_USER` via `test_opt(...)`; operations forward through `EXT2_XATTR_INDEX_USER`; `ext2_xattr_user_handler` exposes the `user.` prefix.
- Risks and study notes: behavior is mount-option dependent, not purely feature-bit dependent. When debugging “missing xattrs”, distinguish unsupported namespace from absent on-disk xattr blocks.

## `sources/bpf-next/fs/ext4/Kconfig`
- Purpose and integration: ext4 build-time feature matrix and user-facing configuration menu.
- Important symbols/config: `EXT4_FS` selects major dependencies (`BUFFER_HEAD`, `JBD2`, `CRC16/32`, `FS_IOMAP`); `EXT4_USE_FOR_EXT2` allows ext4 to service ext2 mounts when `EXT2_FS=n`; optional features include `EXT4_FS_POSIX_ACL`, `EXT4_FS_SECURITY`, `EXT4_DEBUG`, and `EXT4_KUNIT_TESTS`.
- Risks and study notes: this file explains several integration assumptions seen later in code, especially journaling, checksums, encryption helpers, and ACL/security xattr support. `EXT4_USE_FOR_EXT2` is a notable cross-filesystem integration knob.

## `sources/bpf-next/fs/ext4/Makefile`
- Purpose and integration: object composition for the ext4 filesystem and test targets.
- Important symbols/config: `ext4-y` lists the core object set; ACL/security/encryption/verity pieces are added conditionally with `CONFIG_EXT4_FS_POSIX_ACL`, `CONFIG_EXT4_FS_SECURITY`, `CONFIG_FS_ENCRYPTION`, and `CONFIG_FS_VERITY`; KUnit objects are split into `ext4-test-objs` and `ext4-test.o`.
- Risks and study notes: this is the quickest map of ext4 subsystem boundaries. It also shows that many behaviors in the source set are optional and linked only under matching Kconfig selections.

## `sources/bpf-next/fs/ext4/acl.c`
- Purpose and integration: ext4 POSIX ACL serialization/deserialization and VFS ACL hooks, implemented on top of xattrs and journaling.
- Important symbols/config: `ext4_acl_from_disk()` / `ext4_acl_to_disk()` convert between on-disk ACL entries and `struct posix_acl`; `ext4_get_acl()` reads ACL xattrs; `__ext4_set_acl()` writes them through `ext4_xattr_set_handle()`; `ext4_set_acl()` wraps journal credit calculation, transaction start/stop, retry-on-ENOSPC, and possible mode update via `posix_acl_update_mode()`; `ext4_init_acl()` initializes new inode ACLs.
- Risks and study notes: size/count validation is critical because the format is variable-length and tag-dependent. ACL writes are transactional and can mutate inode mode as well as xattrs, so callers must account for both metadata paths.

## `sources/bpf-next/fs/ext4/acl.h`
- Purpose and integration: ext4 ACL wire-format header plus public ACL API declarations.
- Important symbols/config: defines `EXT4_ACL_VERSION`, packed entry/header types, and the sizing helpers `ext4_acl_size()` / `ext4_acl_count()`. Under `CONFIG_EXT4_FS_POSIX_ACL` it exports real hooks; otherwise it provides stubs/`NULL` hooks.
- Risks and study notes: the size/count helpers encode the mixed short/full-entry layout rule and are essential for parsing correctness. This header is the ABI reference for ext4 ACL xattr payloads.

## `sources/bpf-next/fs/ext4/balloc.c`
- Purpose and integration: ext4 block-group arithmetic, bitmap loading/validation, free-space accounting, retry policy, metadata block allocation, and metadata layout helpers.
- Important symbols/config: key helpers include `ext4_get_group_number()`, `ext4_get_group_no_and_offset()`, `ext4_read_block_bitmap_nowait()/wait()/read()`, `ext4_validate_block_bitmap()`, `ext4_has_free_clusters()`, `ext4_claim_free_clusters()`, `ext4_should_retry_alloc()`, `ext4_new_meta_blocks()`, `ext4_count_free_clusters()`, `ext4_bg_has_super()`, `ext4_bg_num_gdb()`, `ext4_num_base_meta_blocks()`, and `ext4_inode_to_goal_block()`. It depends on checksums, group descriptors, journaling state, quotas, mballoc, and mount options.
- Risks and study notes: correctness hinges on many layout feature combinations: `sparse_super`, `sparse_super2`, `meta_bg`, `flex_bg`, cluster-vs-block math, and uninitialized bitmaps. The bitmap-read path has both I/O and validation state machines, including checksum verification and corruption marking, so it is a central integrity boundary.

## `sources/bpf-next/fs/ext4/bitmap.c`
- Purpose and integration: low-level bitmap utilities and checksum helpers for ext4 inode/block bitmaps.
- Important symbols/config: `ext4_count_free()` uses `memweight()` to count unset bits; `ext4_inode_bitmap_csum_verify/set()` and `ext4_block_bitmap_csum_verify/set()` compute and store metadata checksums using `ext4_chksum()` and descriptor checksum fields, with support for high 16-bit checksum extensions when descriptor size allows.
- Risks and study notes: checksum width depends on descriptor size, so partial-field behavior matters for compatibility. This file is small but security/integrity relevant because higher-level bitmap validation trusts these helpers.

## `sources/bpf-next/fs/ext4/block_validity.c`
- Purpose and integration: maintains an rbtree of filesystem “system zones” (metadata blocks and reserved inode extents) to prevent them from being reused as normal file data.
- Important symbols/config: `ext4_setup_system_zone()` builds the tree from per-group metadata plus journal inode extents; `ext4_release_system_zone()` swaps it out under RCU; `ext4_sb_block_valid()` / `ext4_inode_block_valid()` query overlaps; `ext4_check_blockref()` validates block references. Internally it uses `struct ext4_system_zone`, `add_system_zone()`, `ext4_protect_reserved_inode()`, and RCU-managed `struct ext4_system_blocks`.
- Risks and study notes: overlap detection is corruption-sensitive and can return `-EFSCORRUPTED`. The concurrency model matters: writers rebuild and replace the tree, readers traverse under RCU, so this is worth studying with remount/block_validity option changes in mind.

## `sources/bpf-next/fs/ext4/crypto.c`
- Purpose and integration: ext4’s fscrypt adapter layer for filename handling, encryption context xattrs, dummy policies, and password-salt ioctl support.
- Important symbols/config: `ext4_fname_setup_filename()` / `ext4_fname_prepare_lookup()` translate fscrypt names into ext4’s `ext4_filename`; `ext4_ioctl_get_encryption_pwsalt()` lazily initializes `s_encrypt_pw_salt` in the superblock under journal protection; `ext4_get_context()` / `ext4_set_context()` read and write the encryption context xattr; `ext4_cryptops` publishes ext4’s fscrypt operations table.
- Risks and study notes: `ext4_set_context()` has several policy constraints: root directory encryption forbidden, DAX restrictions, inline-data conversion before enabling encryption, and two distinct transaction modes depending on whether a journal handle is already supplied. It is a good entry point for ext4 xattr+journal+fscrypt interaction.

## `sources/bpf-next/fs/ext4/dir.c`
- Purpose and integration: ext4 directory iteration, validation, llseek semantics, htree directory traversal state, encrypted-name emission, and directory file operations.
- Important symbols/config: `ext4_readdir()` handles plain directories, inline-data directories, checksum verification, mapped block lookup, and encrypted name translation; `is_dx_dir()`, `ext4_dx_readdir()`, `hash2pos()/pos2maj_hash()/pos2min_hash()`, and the `struct fname` / `dir_private_info` tree manage htree iteration; `__ext4_check_dir_entry()` and `ext4_check_all_de()` validate directory entries; `ext4_dir_operations` exports the VFS file ops.
- Risks and study notes: there are multiple directory formats in play at once: linear, htree-indexed, inline-data, encrypted, and metadata-checksummed. Readdir correctness depends on `i_version` tracking and careful recovery when offsets point into stale data, so this file is a major interoperability and corruption-handling surface.
