## `sources/bpf-next/fs/ntfs3/ntfs.h`
- Purpose: core NTFS on-disk ABI header. It defines boot sector, MFT record, attribute, index, security, reparse-point, EA, ACL/SID, and other wire-format structs plus small access/validation helpers.
- Important symbols/configuration: `CLST` switches between `u32`/`u64` under `CONFIG_NTFS3_64BIT_CLUSTER`; `NTFS3_CHECK_FREE_CLST` enables extra run/bitmap validation; many `enum` values are stored as little-endian constants (`ATTR_TYPE`, `FILE_ATTRIBUTE`, `NTFS_SIGNATURE`, reparse tags); `MFTRECORD_FIXUP_OFFSET` controls whether newly formatted MFT records use the old or newer fixup layout.
- Dependencies/integration: consumed by all ntfs3 implementation files; relies on kernel endian helpers, `Add2Ptr`/`PtrOffset` style pointer math from shared headers, and `static_assert` to freeze binary layout.
- Risks and study notes: helpers often assume caller already validated bounds; several bit tests operate directly on little-endian fields; layout correctness is critical because many structs are variable-length and parsed by offset fields (`name_off`, `data_off`, `run_off`); `resident_data_ex`, `hdr_first_de`, `mi`-side helpers are the main safe-entry points worth tracing first.

## `sources/bpf-next/fs/ntfs3/ntfs_fs.h`
- Purpose: ntfs3 in-core interface header. It defines runtime state (`ntfs_sb_info`, `ntfs_inode`, `mft_inode`, `wnd_bitmap`, `ntfs_index`, `runs_tree`) and declares nearly all cross-file APIs.
- Important symbols/configuration: custom NTFS error numbers (`E_NTFS_*`), mount flags/options (`ntfs_mount_options`), inode flags (`NI_FLAG_*`), allocation options (`ALLOCATE_OPT`), and index/bitmap lock classes. `ntfs_sb_info` is the central mount object holding bitmap state, MFT state, security/reparse/object-id indexes, compression contexts, and mount options.
- Dependencies/integration: includes `ntfs.h`, many Linux VFS/MM/block headers, and prototypes every major subsystem (`attrib.c`, `record.c`, `run.c`, `super.c`, `xattr.c`, etc.), so it is the glue contract for the ntfs3 module.
- Risks and study notes: concurrency is lock-heavy and distributed (`ni_lock`, run `rw_semaphore`s, bitmap locks); `ntfs_inode` uses a union for dir-vs-file state, so interpretation depends on flags/type; inline helpers mutate endian fields and dirty state directly; following `ntfs_sb_info`, `ntfs_inode`, then run/bitmap helpers gives the clearest map of the codebase.

## `sources/bpf-next/fs/ntfs3/record.c`
- Purpose: MFT-record manipulation layer. It allocates, reads, validates, formats, mutates, and writes individual NTFS records and their embedded attributes.
- Important symbols/functions: `mi_read()` loads an MFT record and retries after expanding `$MFT` runs on `-ENOENT`; `mi_enum_attr()` is the main structural validator for attribute walks; `mi_find_attr()` does exact type/name/id lookup; `mi_format_new()` clones the prebuilt `sbi->new_rec` template; `mi_insert_attr()`, `mi_remove_attr()`, `mi_resize_attr()`, and `mi_pack_runs()` perform in-record surgery.
- Dependencies/integration: depends on `ntfs_read_bh`, `attr_load_runs_vcn`, `run_pack`, `ntfs_cmp_names`, and mount state from `ntfs_sb_info`; its validation results directly affect inode health via `_ntfs_bad_inode()`.
- Risks and study notes: this file is the main corruption gate. `mi_enum_attr()` enforces ordering, alignment, resident/nonresident invariants, and cluster-aligned sizes; fixup failures are tolerated by marking the record dirty, but logical corruption becomes `-EINVAL`; attribute insertion/removal relies on `memmove`, so off-by-one/size bugs here are high impact.

## `sources/bpf-next/fs/ntfs3/run.c`
- Purpose: implementation of NTFS runlists, mapping VCN ranges to LCN ranges via an in-memory extent array and NTFS mapping-pairs pack/unpack logic.
- Important symbols/functions: private `struct ntfs_run`; `run_lookup()` binary-searches the array; `run_add_entry()` inserts/merges/splits extents; `run_truncate*`, `run_insert_range*`, `run_collapse_range()`, `run_remove_range()` mutate mappings; `run_pack()` and `run_unpack()` translate to/from on-disk packed runs; `run_unpack_ex()` optionally cross-checks allocated clusters against the volume bitmap.
- Dependencies/integration: used by attribute loading/allocation, bitmap management, and log replay. It depends on `wnd_bitmap`, `mark_as_free_ex()`, and compile-time `CONFIG_NTFS3_64BIT_CLUSTER` / `NTFS3_CHECK_FREE_CLST`.
- Risks and study notes: `run_add_entry()` has the densest logic, including recursive tail reinsertion and overlap normalization; packing/unpacking must preserve signed delta-LCN encoding and sparse-run semantics; `RUN_DEALLOCATE` is a sentinel with side effects, so callers can trigger cluster freeing during unpack.

## `sources/bpf-next/fs/ntfs3/super.c`
- Purpose: ntfs3 mount lifecycle and superblock implementation. It parses mount options, reads boot metadata, constructs `ntfs_sb_info`, mounts core metadata files, exposes procfs info, and registers the filesystem.
- Important symbols/functions: `ntfs_fs_parse_param()` and `ntfs_fs_parameters` define mount options; `ntfs_init_from_boot()` validates the NTFS boot sector and builds core geometry plus `sbi->new_rec`; `ntfs_fill_super()` is the main mount sequence; `ntfs_sync_fs()`, `ntfs_put_super()`, `ntfs_statfs()`, `ntfs_discard()` implement runtime superblock behavior; `ntfs_set_shared()` / `ntfs_put_shared()` share upcase tables across mounts.
- Dependencies/integration: ties together VFS `fs_context`, block I/O, inode cache, log replay, security/reparse/object-id init, and metadata files `$Volume`, `$LogFile`, `$MFT`, `$Bitmap`, `$BadClus`, `$AttrDef`, `$UpCase`, root.
- Risks and study notes: mount error handling is long and stateful; alternative-boot fallback can later rewrite the primary boot sector; mount RW is blocked if the journal needs replay or volume is dirty without `force`; global shared-upcase state is capped to eight entries and protected by a spinlock.

## `sources/bpf-next/fs/ntfs3/upcase.c`
- Purpose: NTFS name comparison and hashing helpers using the on-disk upcase table.
- Important symbols/functions: `upcase_unicode_char()` fast-paths ASCII `a-z` then uses the upcase table; `ntfs_cmp_names()` compares little-endian UTF-16 names; `ntfs_cmp_names_cpu()` compares CPU-endian to little-endian; `ntfs_names_hash()` feeds folded characters into `partial_name_hash()`.
- Dependencies/integration: used by directory lookup, dcache hashing, and attribute ordering logic such as `compare_attr()` in `record.c`.
- Risks and study notes: the `bothcase` path deliberately prefers exact match and only falls back to folded comparison on mismatch, so ordering semantics are subtle; behavior depends on a valid upcase table being loaded into `sbi->upcase`.

## `sources/bpf-next/fs/ntfs3/xattr.c`
- Purpose: NTFS extended-attribute and xattr bridge, plus POSIX ACL and WSL metadata support built on NTFS `ATTR_EA_INFO`/`ATTR_EA`.
- Important symbols/functions: `ntfs_read_ea()` reads and validates EA storage; `ntfs_get_ea()`, `ntfs_set_ea()`, `ntfs_list_ea()` are the core EA operations; `ntfs_getxattr()` / `ntfs_setxattr()` expose special `system.*` names for DOS flags, NTFS flags, and security descriptors; `ntfs_save_wsl_perm()` / `ntfs_get_wsl_perm()` persist `$LX*` metadata; under `CONFIG_NTFS3_FS_POSIX_ACL`, ACLs are serialized through EA names matching Linux ACL xattrs.
- Dependencies/integration: uses inode attribute search/update helpers, run loading for nonresident EA data, security-id lookup/insertion, and VFS xattr/ACL APIs.
- Risks and study notes: updates span both `ATTR_EA_INFO` and `ATTR_EA`, and may resize the EA attribute before rewriting data; corrupted EA payloads mark the volume dirty; the empty-prefix xattr handler means ordinary xattr names are passed directly into NTFS EA storage.

## `sources/bpf-next/fs/nullfs.c`
- Purpose: minimal in-kernel “empty immutable filesystem” implementation.
- Important symbols/functions: `nullfs_fs_fill_super()` builds a single root inode/dentry, marks the root inode immutable, and uses `make_empty_dir_inode()`; `nullfs_fs_get_tree()` uses `get_tree_single()`; `nullfs_init_fs_context()` forces `fc->global = true`, `SB_NOUSER`, and `SB_I_NOEXEC | SB_I_NODEV`.
- Dependencies/integration: only depends on generic VFS helpers like `simple_statfs`, `new_inode`, `d_make_root`, and anonymous-superblock teardown via `kill_anon_super`.
- Risks and study notes: intentionally has no export ops, xattrs, or mount parameter parsing; comments state it is a single global instance for now, so multi-instance support would require structural changes.

## `sources/bpf-next/fs/ocfs2/Kconfig`
- Purpose: build-time configuration for OCFS2 and its clustering/debug options.
- Important symbols/configuration: `OCFS2_FS` is the main tristate and selects core subsystems (`BUFFER_HEAD`, `JBD2`, `CRC32`, quotas, `FS_POSIX_ACL`, `LEGACY_DIRECT_IO`); `OCFS2_FS_O2CB` and `OCFS2_FS_USERSPACE_CLUSTER` choose clustering stacks; `OCFS2_FS_STATS`, `OCFS2_DEBUG_MASKLOG`, and `OCFS2_DEBUG_FS` gate statistics and debugging checks.
- Dependencies/integration: determines which OCFS2 objects/subdirectories are compiled and whether ACL support/debugging code is available to the rest of the module.
- Risks and study notes: several options default to `y`, so a typical build includes both clustering backends and mask logging; debug options explicitly trade memory/performance for diagnostics.

## `sources/bpf-next/fs/ocfs2/Makefile`
- Purpose: OCFS2 object composition and subdirectory wiring.
- Important symbols/configuration: `ocfs2-objs` aggregates the main filesystem sources including `acl.o`, `xattr.o`, journaling, extent, quota, and file/inode logic; separate linked units exist for `ocfs2_stackglue`, `ocfs2_stack_o2cb`, and `ocfs2_stack_user`.
- Dependencies/integration: honors Kconfig via `obj-$(CONFIG_...)`; always adds `cluster/` when `CONFIG_OCFS2_FS` is enabled for masklog support; conditionally includes `dlm/` and `dlmfs/`.
- Risks and study notes: this file is the quickest way to see OCFS2’s compilation boundaries and optional stack layering; `ccflags-y := -I$(src)` means local headers are expected to be referenced broadly.

## `sources/bpf-next/fs/ocfs2/acl.c`
- Purpose: POSIX ACL implementation for OCFS2, storing ACLs in xattrs and keeping inode mode synchronized with ACL state.
- Important symbols/functions: `ocfs2_acl_from_xattr()` / `ocfs2_acl_to_xattr()` translate between on-disk xattr bytes and `struct posix_acl`; `ocfs2_get_acl_nolock()` fetches ACL xattrs by OCFS2 xattr index; `ocfs2_acl_set_mode()` journals mode/ctime updates into the dinode; `ocfs2_set_acl()` persists ACL xattrs; `ocfs2_iop_get_acl()`, `ocfs2_iop_set_acl()`, `ocfs2_acl_chmod()`, and `ocfs2_init_acl()` are the VFS-facing entry points.
- Dependencies/integration: depends on OCFS2 inode locks, xattr code, journaling, transaction handles, buffer-head based dinode access, and VFS POSIX ACL helpers.
- Risks and study notes: lock/transaction ownership is split across helper layers (`handle` and `di_bh` may be supplied or created internally); inode mode is updated separately from ACL xattr persistence; the conversion code sizes entries using `struct posix_acl_entry` while casting buffers to `struct ocfs2_acl_entry`, so layout compatibility is assumed rather than asserted here.

## `sources/bpf-next/fs/ocfs2/acl.h`
- Purpose: small public ACL interface for OCFS2.
- Important symbols/configuration: defines on-disk `struct ocfs2_acl_entry` (`e_tag`, `e_perm`, `e_id`) and declares the exported ACL operations `ocfs2_iop_get_acl()`, `ocfs2_iop_set_acl()`, `ocfs2_acl_chmod()`, and `ocfs2_init_acl()`.
- Dependencies/integration: includes `linux/posix_acl_xattr.h`; its prototypes tie ACL code to buffer-head, transaction, allocation-context, and inode paths elsewhere in OCFS2.
- Risks and study notes: this header carries the on-disk ACL entry layout but has no explicit size/layout assertion; if tracing ACL behavior, pair it directly with `acl.c` and the OCFS2 xattr code it calls.
