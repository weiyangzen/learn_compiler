## `sources/bpf-next/fs/quota/dquot.c`
- **Purpose:** Core VFS disk quota engine: dquot lifetime, cache/hash/list management, inode attachment, quota accounting, writeback/sync, quota on/off, userspace-facing quota state, and warning delivery orchestration.
- **Important symbols/config:** Global locking model is explicit and central: `dq_list_lock`, `dq_state_lock`, `dq_data_lock`, per-dquot `dq_lock`, per-dquot `dq_dqb_lock`, plus `dquot_srcu`. Core global state includes `quota_formats`, `module_names`, `dquot_cachep`, `quota_unbound_wq`, hash table `dquot_hash`, and lists `inuse_list`, `free_dquots`, `releasing_dquots`. Exported operations include `dqget`, `dqput`, `dquot_initialize`, `dquot_transfer`, `dquot_disable`, `dquot_load_quota_sb`, `dquot_quota_sync`, and `dquot_operations`.
- **Dependencies:** Relies on filesystem quota hooks through `sb->dq_op`, `sb->s_qcop`, `sb->s_op->quota_read/quota_write/sync_fs`, and inode-specific `get_dquots`, `get_projid`, `get_reserved_space`, `get_inode_usage`. Uses `qid_eq`/`from_kqid`, generic warning netlink via `quota_send_warning`, and format modules registered by `register_quota_format`.
- **Integration role:** This is the quota subsystem hub. `quota.c` translates syscalls into `s_qcop` calls that land here; format backends (`quota_v1.c`, `quota_v2.c`) supply file-format-specific IO; `netlink.c` handles warning transport; inode/block allocation paths call into the exported quota accounting helpers.
- **Risks:** Concurrency is the dominant risk area: SRCU-protected inode dquot pointers, quotaoff races, delayed release via workqueue, and strict lock ordering. `invalidate_dquots()` depends on a single waiter assumption. State transitions during partial failures can leave dirty/inactive dquots returning `-EIO`. Several paths continue after errors to preserve consistency, so caller-visible success does not always imply no quota warning or partial backend trouble.
- **Study notes:** Trace the lifecycle `dqget -> dquot_acquire -> mark dirty -> dqput -> quota_release_workfn`. Then study inode hookup (`__dquot_initialize`, `__dquot_drop`) and the two major state-machine paths: quota enable/disable and transfer/accounting (`__dquot_alloc_space`, `dquot_alloc_inode`, `__dquot_transfer`).

## `sources/bpf-next/fs/quota/kqid.c`
- **Purpose:** Small helper layer for typed quota IDs (`struct kqid`) covering equality, ordering, namespace mapping, and validity checks.
- **Important symbols/config:** `qid_eq`, `qid_lt`, `from_kqid`, `from_kqid_munged`, `qid_valid`. Dispatch is by `kqid.type` across `USRQUOTA`, `GRPQUOTA`, `PRJQUOTA`; default cases `BUG()`.
- **Dependencies:** Wraps generic kernel ID helpers like `uid_eq`, `gid_eq`, `projid_eq`, `from_kuid`, `from_kgid`, `from_kprojid`, and their `_munged`/`_valid` variants.
- **Integration role:** Used pervasively by quota cache lookup/hash/serialization code to compare or materialize quota IDs across namespaces. `dquot.c`, `quota_tree.c`, `quota.c`, and `netlink.c` all depend on these semantics.
- **Risks:** Invalid `type` is treated as kernel bug, not recoverable input. Namespace conversions can fail in `from_kqid`; callers that need non-failing behavior must use `from_kqid_munged`.
- **Study notes:** The key design point is that quotas are typed IDs, not raw integers. Namespace-sensitive conversion is part of ABI behavior, especially when emitting userspace-visible IDs.

## `sources/bpf-next/fs/quota/netlink.c`
- **Purpose:** Generic netlink interface for quota warnings.
- **Important symbols/config:** Defines family `quota_genl_family` with name `"VFS_DQUOT"`, version `1`, and multicast group `"events"`. Main exported entry point is `quota_send_warning`.
- **Dependencies:** Uses generic netlink helpers (`genlmsg_new`, `genlmsg_put`, `nla_put_*`, `genlmsg_multicast`) and quota ID conversion via `from_kqid_munged`. Uses `current_uid()` to report the actor causing the warning.
- **Integration role:** `dquot.c` calls `quota_send_warning()` after warning preparation; filesystems not using full dquot infrastructure can also emit warnings through this common channel.
- **Risks:** Allocation/composition failures only log and drop the notification. Message sizing is precomputed manually, so attribute additions would need coordinated updates. IDs are emitted in `init_user_ns`, not caller namespace.
- **Study notes:** Useful for ABI tracing: warning payload carries quota type, exceeded ID, warning code, device major/minor, and causing UID.

## `sources/bpf-next/fs/quota/quota.c`
- **Purpose:** Syscall-facing quota control layer used even when full VFS quota support is absent; translates `quotactl`/`quotactl_fd` commands into filesystem quota ops and marshals legacy/XFS-style userspace structs.
- **Important symbols/config:** Permission gate `check_quotactl_permission`; command dispatch `do_quotactl`; syscall entrypoints `SYSCALL_DEFINE4(quotactl)` and `SYSCALL_DEFINE4(quotactl_fd)`. Conversion helpers bridge `if_dqblk`, `qc_dqblk`, `fs_disk_quota`, `fs_quota_stat`, and `qc_state/qc_info`.
- **Dependencies:** Depends on `sb->s_qcop` methods, quota ID helpers (`make_kqid`, `from_kqid`, mapping checks), security hooks, mount/superblock acquisition helpers, compat layout fixups, and generic VFS write/freeze coordination.
- **Integration role:** This is the ABI adapter above `dquot.c` and filesystem quota implementations. It normalizes old quotactl commands, extended XFS-style commands, and per-fd/device-based lookup flows.
- **Risks:** ABI translation is subtle: unit conversions (`qbtos`, `stoqb`, XFS BB conversions), compat alignment fixups, and mixed semantics for type-specific flags. `Q_GETQUOTA` can be write-like because backend acquire may allocate on disk. Freeze/thaw and exclusive `s_umount` handling are correctness-critical.
- **Study notes:** Best read in three passes: command permission logic, userspace struct conversion, then superblock acquisition and locking strategy for `quotactl` vs `quotactl_fd`.

## `sources/bpf-next/fs/quota/quota_tree.c`
- **Purpose:** Shared trie-based on-disk quota tree implementation for v2 quota formats: block allocation, leaf entry lookup, insert/delete, scanning next ID, and quota record IO.
- **Important symbols/config:** Internal geometry helpers `__get_index`, `get_index`, `qtree_dqstr_in_blk`; exported helpers `qtree_entry_unused`, `qtree_write_dquot`, `qtree_delete_dquot`, `qtree_read_dquot`, `qtree_release_dquot`, `qtree_get_next_id`. `MAX_QTREE_DEPTH` limits recursion.
- **Dependencies:** Uses `struct qtree_mem_dqinfo` and format callbacks `dqi_ops` from the v2 layer, plus filesystem `quota_read/quota_write`, `mark_info_dirty`, `from_kqid`, and quota error logging.
- **Integration role:** `quota_v2.c` provides format-specific serialization/deserialization and delegates generic tree storage mechanics here.
- **Risks:** Corruption handling is prominent: range checks, cycle detection, and block-header validation return `-EUCLEAN`/`-EIO`. Many operations allocate temporary buffers and recurse, so memory pressure and deep-tree assumptions matter. Free-list and tree-link consistency are delicate.
- **Study notes:** Follow the storage model first: root at `QT_TREEOFF`, internal blocks of child references, leaf data blocks with `qt_disk_dqdbheader` plus packed records. Then inspect `find_free_dqentry`, `do_insert_tree`, and `remove_tree` as the core mutators.

## `sources/bpf-next/fs/quota/quota_tree.h`
- **Purpose:** Minimal shared on-disk layout definitions for quota-tree blocks.
- **Important symbols/config:** `struct qt_disk_dqdbheader` stores free-list linkage and entry count for a data block. `QT_TREEOFF` fixes the tree root block number to `1`.
- **Dependencies:** Included by `quota_tree.c` and `quota_v2.c`; assumes little-endian on-disk encoding via `__le*`.
- **Integration role:** Defines the block header ABI for v2 quota tree data blocks.
- **Risks:** Layout stability matters; any field changes are on-disk format changes.
- **Study notes:** The header is intentionally padded to 16 bytes so data-entry packing in a quota block is predictable.

## `sources/bpf-next/fs/quota/quota_v1.c`
- **Purpose:** Old VFS quota format backend using fixed-position records indexed directly by raw ID.
- **Important symbols/config:** Conversion helpers `v1_stoqb`, `v1_qbtos`, `v1_disk2mem_dqblk`, `v1_mem2disk_dqblk`; backend ops `v1_read_dqblk`, `v1_commit_dqblk`, `v1_read_file_info`, `v1_write_file_info`, `v1_check_quota_file`; registered as `QFMT_VFS_OLD`.
- **Dependencies:** Depends on `quotaio_v1.h` disk layout, generic quota core registration, `dqstats`, `dq_data_lock`, and filesystem `quota_read/quota_write`.
- **Integration role:** Plug-in format module consumed by `dquot.c` through `quota_format_type` registration and `find_quota_format()`.
- **Risks:** Format uses architecture-dependent `unsigned long` times in `struct v1_disk_dqblk`, making disk ABI legacy-sensitive. `v1_check_quota_file()` tries to reject newer-format files heuristically. Only user/group magics are visible here; project quota support is absent.
- **Study notes:** Contrast this file with `quota_v2.c`: v1 is simple direct indexing with record `v1_dqoff(id)`, while v2 adds headers, block management, and tree lookup.

## `sources/bpf-next/fs/quota/quota_v2.c`
- **Purpose:** Newer VFS quota format backend supporting v2 revision 0 and 1 using the shared quota tree.
- **Important symbols/config:** Versioned serializers `v2r0_*` and `v2r1_*`; header/info readers `v2_read_header`, `v2_read_file_info`, `v2_write_file_info`; IO methods `v2_read_dquot`, `v2_write_dquot`, `v2_release_dquot`, `v2_get_next_id`. Registers `QFMT_VFS_V0` and `QFMT_VFS_V1`.
- **Dependencies:** Uses `quota_tree.c` for storage, `quotaio_v2.h` for on-disk structs, `dqio_sem` for quota-file serialization, and generic quota registration from `dquot.c`.
- **Integration role:** Supplies the format-specific half of the v2 quota system: file validation, quota-file metadata loading, and record encoding/decoding. The shared tree handles placement and lookup.
- **Risks:** On-disk sanity checks are critical: file size vs block count, free-block/free-entry ranges, and version matching. Version 0 vs 1 changes size limits and field widths. `dqi_priv` allocation/lifetime must stay synchronized with `free_file_info`.
- **Study notes:** Read with `quota_tree.c` side by side. The main conceptual split is: this file knows record format and global quota-file headers; the tree code knows placement and traversal.

## `sources/bpf-next/fs/quota/quotaio_v1.h`
- **Purpose:** On-disk structure and constants for the legacy quota format.
- **Important symbols/config:** Grace defaults `MAX_IQ_TIME`, `MAX_DQ_TIME`; disk record `struct v1_disk_dqblk`; offset macro `v1_dqoff(UID)`.
- **Dependencies:** Consumed by `quota_v1.c`.
- **Integration role:** Defines the legacy quota file ABI used by the v1 backend.
- **Risks:** `unsigned long` timer fields are explicitly architecture-size-dependent, which is a legacy format hazard.
- **Study notes:** The format is array-indexed by ID, unlike the tree-based v2 format.

## `sources/bpf-next/fs/quota/quotaio_v2.h`
- **Purpose:** On-disk definitions for v2 quota headers, info block, and revisioned quota records.
- **Important symbols/config:** `V2_INITQMAGICS`, `V2_INITQVERSIONS`, `struct v2_disk_dqheader`, `struct v2r0_disk_dqblk`, `struct v2r1_disk_dqblk`, `struct v2_disk_dqinfo`, plus layout constants `V2_DQINFOOFF` and `V2_DQBLKSIZE_BITS`.
- **Dependencies:** Used by `quota_v2.c`; tree layout is complemented by `quota_tree.h`.
- **Integration role:** Encodes the persistent ABI for modern quota files and revisions.
- **Risks:** Revision 0 and 1 differ materially in width of quota fields; callers must match serializer to header version.
- **Study notes:** `v2r0` mixes 32-bit limits with 64-bit usage/timers; `v2r1` expands limits/inode counts to 64-bit.

## `sources/bpf-next/fs/ramfs/Makefile`
- **Purpose:** Build wiring for ramfs objects.
- **Important symbols/config:** Always builds `ramfs.o`; selects `file-mmu.o` when `CONFIG_MMU=y`, otherwise `file-nommu.o`, plus `inode.o`.
- **Dependencies:** Controlled by Kbuild `file-mmu-$(CONFIG_MMU)` pattern.
- **Integration role:** Chooses the file-operations implementation appropriate to MMU vs NOMMU environments.
- **Risks:** Behavior differs materially by config, especially around mmap and truncate semantics.
- **Study notes:** This file explains why `ramfs_file_operations` is defined in two mutually exclusive source files.

## `sources/bpf-next/fs/ramfs/file-mmu.c`
- **Purpose:** MMU-mode regular-file operations for ramfs.
- **Important symbols/config:** `ramfs_file_operations` uses generic buffered IO, `generic_file_mmap_prepare`, `noop_fsync`, splice helpers, `generic_file_llseek`, and a thin `get_unmapped_area` wrapper. `ramfs_file_inode_operations` uses `simple_setattr`/`simple_getattr`.
- **Dependencies:** Pure VFS/generic MM helpers; includes local `internal.h` for exported inode ops declaration.
- **Integration role:** Attached to regular ramfs inodes by `ramfs_get_inode()` in `inode.c` when `CONFIG_MMU` is enabled.
- **Risks:** Very little filesystem-specific logic; correctness depends on generic pagecache/VFS helpers.
- **Study notes:** This is the “minimal ramfs” path. Compare with `file-nommu.c` to see where NOMMU needs explicit page management and resize policy.

## `sources/bpf-next/fs/ramfs/file-nommu.c`
- **Purpose:** NOMMU-specific ramfs file and mmap support, including contiguous-page expansion for shared mappings and custom resize behavior.
- **Important symbols/config:** `ramfs_file_operations` adds `mmap_capabilities`, `ramfs_nommu_mmap_prepare`, and custom `get_unmapped_area`; custom setattr path `ramfs_nommu_setattr`; page preallocation helper `ramfs_nommu_expand_for_mapping`.
- **Dependencies:** Uses NOMMU VM helpers, page cache insertion, folio batch scanning, and generic file IO/splice helpers.
- **Integration role:** Replaces the MMU file-ops path under `!CONFIG_MMU`; enables shared mapping semantics by materializing contiguous pages inside the inode mapping.
- **Risks:** Manual high-order allocation and page-cache population are fragile under memory pressure. `ramfs_nommu_get_unmapped_area()` requires physically contiguous folios and returns `-ENOSYS` if mapping constraints are not met. Resize semantics differ from generic truncate and must avoid cutting off shared mappings.
- **Study notes:** The most important path is size growth from zero: it assumes truncate-to-size may be preparing a shared mmap and allocates backing pages eagerly.

## `sources/bpf-next/fs/ramfs/inode.c`
- **Purpose:** Core ramfs filesystem implementation: inode creation, directory operations, mount option parsing, superblock setup, and filesystem registration.
- **Important symbols/config:** `ramfs_get_inode`, `ramfs_mknod`, `ramfs_mkdir`, `ramfs_create`, `ramfs_symlink`, `ramfs_tmpfile`; mount option state in `ramfs_fs_info`; fs context ops `ramfs_context_ops`; filesystem type `ramfs_fs_type`. Only parsed mount option is `mode`.
- **Dependencies:** Uses generic simplefs helpers (`simple_lookup`, `simple_dir_operations`, `simple_statfs`, etc.), security xattr initialization hooks, page symlink support, and ramfs file ops from the MMU/NOMMU-specific source.
- **Integration role:** This is the ramfs entry point registered at `fs_initcall`. It binds the generic inode/file operations together and exposes the mountable `ramfs` filesystem.
- **Risks:** Ramfs has no size limits or reclaim policy visible here; pages are marked unevictable and inode mappings use `GFP_HIGHUSER`. Mount-option parsing intentionally ignores unknown options for compatibility.
- **Study notes:** `ramfs_get_inode()` is the best overview function: it shows how file type drives inode ops/fops and how ramfs relies almost entirely on generic VFS/pagecache machinery.

## `sources/bpf-next/fs/ramfs/internal.h`
- **Purpose:** Minimal internal declaration shared by ramfs translation units.
- **Important symbols/config:** Declares `ramfs_file_inode_operations`.
- **Dependencies:** Included by both MMU/NOMMU file-op sources and `inode.c`.
- **Integration role:** Keeps the per-config file-op implementation decoupled from `inode.c`.
- **Risks:** Very small surface; only useful because the concrete definition is config-dependent.
- **Study notes:** This header reflects how little private interface ramfs needs.

## `sources/bpf-next/fs/read_write.c`
- **Purpose:** Central VFS implementation for seek/read/write/readv/writev/pread/pwrite/sendfile/copy_file_range-related generic helpers and syscalls.
- **Important symbols/config:** Core helpers include `vfs_setpos`, `generic_file_llseek_size`, `generic_llseek_cookie`, `rw_verify_area`, `kernel_read`, `kernel_write`, `vfs_read`, `vfs_write`, `vfs_iter_read/write`, `vfs_copy_file_range`, `generic_write_check_limits`, `generic_write_checks`, and `generic_file_rw_checks`. Exports `generic_ro_fops`.
- **Dependencies:** Heavy use of file operation callbacks (`read_iter`, `write_iter`, `copy_file_range`, `remap_file_range`), security hooks, fsnotify, iov_iter import, splice, and compat syscall plumbing.
- **Integration role:** This is shared VFS infrastructure that most filesystems and kernel subsystems build on. `ramfs` uses several generic file helpers defined or referenced here.
- **Risks:** Many subtle ABI and locking behaviors live here: `SEEK_CUR` synchronization, signed vs unsigned offsets, partial-success semantics for copy operations, compat overflow behavior, and the rule that `->read_iter` and `->read` both being present is treated as unsupported for kernel IO wrappers.
- **Study notes:** Split into conceptual blocks: seek helpers, basic read/write paths, vectored IO, sendfile/copy_file_range, then write-limit enforcement. This file is a key VFS ABI reference.

## `sources/bpf-next/fs/readdir.c`
- **Purpose:** Generic directory iteration and `readdir/getdents/getdents64` syscall plumbing, including compat variants and wrapper support for old exclusive iterators.
- **Important symbols/config:** `wrap_directory_iterator`, `iterate_dir`, `verify_dirent_name`, fill callbacks `fillonedir`, `filldir`, `filldir64`, and compat equivalents; syscall entrypoints for old and modern directory reading ABIs.
- **Dependencies:** Depends on `file->f_op->iterate_shared`, inode `i_rwsem`, fsnotify/security permission hooks, and usercopy helpers.
- **Integration role:** Provides the common bridge from filesystem directory iteration callbacks to userspace dirent layouts and syscall semantics.
- **Risks:** User ABI packing is delicate: record alignment, overflow checks on inode numbers, last-entry `d_off` fixup, and soft stopping on signals. `verify_dirent_name` treats malformed names as filesystem corruption (`-EIO`).
- **Study notes:** The key modern path is `iterate_dir()` plus `filldir64()`. `wrap_directory_iterator()` exists specifically for filesystems not converted to shared iteration semantics.

## `sources/bpf-next/fs/remap_range.c`
- **Purpose:** Generic VFS helpers for file range remap/clone/dedupe validation and execution.
- **Important symbols/config:** `generic_remap_checks`, `remap_verify_area`, `__generic_remap_file_range_prep`, `generic_remap_file_range_prep`, `vfs_clone_file_range`, `vfs_dedupe_file_range_one`, `vfs_dedupe_file_range`, plus internal pagecache comparison helpers for dedupe.
- **Dependencies:** Uses file/inode mode checks, write limits, fs block alignment, DAX compare hooks, folio/pagecache reads, fsnotify, and filesystem `remap_file_range` / `copy_file_range` ops.
- **Integration role:** Sits beneath syscall and filesystem-specific remap implementations, enforcing common policy and fallback behavior.
- **Risks:** Alignment and EOF rules are subtle, especially partial EOF block handling and `REMAP_FILE_CAN_SHORTEN`. Dedupe requires byte-for-byte comparison and permission checks on destination files. Same-file overlap is rejected.
- **Study notes:** Read `generic_remap_checks` and `generic_remap_check_len` first; they encode most of the externally visible validation policy.

## `sources/bpf-next/fs/resctrl/Kconfig`
- **Purpose:** Kconfig definitions for the `resctrl` filesystem and related pseudo-lock/RMID allocator behavior.
- **Important symbols/config:** `RESCTRL_FS` depends on `ARCH_HAS_CPU_RESCTRL`, selects `KERNFS` and optionally `PROC_CPU_RESCTRL`. `RESCTRL_FS_PSEUDO_LOCK` depends on `RESCTRL_FS`. `RESCTRL_RMID_DEPENDS_ON_CLOSID` is an architecture-driven boolean.
- **Dependencies:** Architecture capability gates and `PROC_FS` for proc exposure.
- **Integration role:** Controls whether the resctrl filesystem and optional features are built and exposed to userspace.
- **Risks:** Feature availability is architecture- and config-dependent; pseudo-lock and RMID/CLOSID behavior are not generic.
- **Study notes:** This file is only build/config metadata here; implementation details live elsewhere.

## `sources/bpf-next/fs/resctrl/Makefile`
- **Purpose:** Build rules for resctrl sources.
- **Important symbols/config:** `CONFIG_RESCTRL_FS` builds `rdtgroup.o`, `ctrlmondata.o`, `monitor.o`; `CONFIG_RESCTRL_FS_PSEUDO_LOCK` adds `pseudo_lock.o`. `CFLAGS_monitor.o = -I$(src)` supports recursive `define_trace.h` include patterns.
- **Dependencies:** Pure Kbuild wiring keyed by the Kconfig symbols above.
- **Integration role:** Maps feature config to object composition for the resctrl subsystem.
- **Risks:** The custom include flag for `monitor.o` is easy to miss when moving trace definitions.
- **Study notes:** Useful as a quick index of the main implementation units for resctrl.
