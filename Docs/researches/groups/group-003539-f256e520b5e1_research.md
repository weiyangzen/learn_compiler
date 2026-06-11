## `sources/bpf-next/fs/btrfs/print-tree.c`
- Purpose: debug/inspection formatter for Btrfs tree blocks. `btrfs_print_leaf()` dumps typed leaf items, and `btrfs_print_tree()` dumps internal nodes and can recursively follow child pointers.
- Important symbols: `root_map` and `btrfs_root_name()` stringify well-known root objectids; `key_type_string()` maps key types to readable names; per-item helpers like `print_extent_item()`, `print_inode_item()`, `print_dir_item()`, `print_file_extent_item()`, `print_chunk()`, and `print_raid_stripe_key()` decode on-disk structures via accessor helpers.
- Dependencies/config: tightly coupled to Btrfs on-disk accessor APIs from `ctree.h`, `accessors.h`, `disk-io.h`, `file-item.h`, `raid-stripe-tree.h`; logging goes through `pr_info`/`btrfs_*`; `print_eb_refs_lock()` is active only under `CONFIG_BTRFS_DEBUG`; `print_extent_owner_ref()` asserts `SIMPLE_QUOTA` incompat mode.
- Integration role: kernel-side diagnostics for tree contents, including newer item kinds such as RAID stripe and remap items. Recursive follow mode uses `read_tree_block()` plus `btrfs_tree_parent_check` to validate child reads before descending.
- Risks: mostly read-only, but correctness depends on item-size validation and type decoding. Some helpers validate minimally (`print_extent_item()` checks base size, `print_uuid_item()` enforces `u64` alignment), while others iterate variable-length payloads without explicit tree-checking here. Recursive `follow` can be expensive and hits `BUG()` on structural mismatches.
- Study notes: useful as a map of Btrfs leaf item layouts actually expected by the kernel; watch the distinction between inline refs inside extent items versus standalone ref items, and between metadata/tree-block extents and file extents.

## `sources/bpf-next/fs/btrfs/print-tree.h`
- Purpose: small public interface for the tree-printing helpers.
- Important symbols: `BTRFS_ROOT_NAME_BUF_LEN` sizes caller-provided storage for `btrfs_root_name()`; exported APIs are `btrfs_print_leaf()`, `btrfs_print_tree()`, and `btrfs_root_name()`.
- Dependencies/config: only forward-declares `struct extent_buffer` and `struct btrfs_key`; includes `linux/types.h`.
- Integration role: lets other Btrfs code request formatted dumps without exposing implementation details from `print-tree.c`.
- Risks/study notes: caller must provide a buffer of at least `BTRFS_ROOT_NAME_BUF_LEN` for dynamic root names such as tree reloc entries.

## `sources/bpf-next/fs/btrfs/props.c`
- Purpose: inode property subsystem built on Btrfs xattrs under `XATTR_BTRFS_PREFIX`. It validates, stores, loads, applies, and inherits supported properties.
- Important symbols: `struct prop_handler` defines the property plugin contract (`validate`, `apply`, `extract`, `ignore`, `inheritable`); `prop_handlers_ht` is a hash table keyed by `btrfs_name_hash`; main entry points are `btrfs_validate_prop()`, `btrfs_set_prop()`, `btrfs_load_inode_props()`, `btrfs_inode_inherit_props()`, and `btrfs_props_init()`.
- Supported property in visible code: only `"btrfs.compression"` via `prop_compression_*`. Validation accepts normal compression names plus `"no"`/`"none"`; apply toggles inode flags and may set filesystem incompat bits for `COMPRESS_LZO`/`COMPRESS_ZSTD`; ignore suppresses useless xattrs on non-file/non-directory inodes.
- Dependencies/config: uses xattr helpers (`btrfs_setxattr`), directory-item iteration over `BTRFS_XATTR_ITEM_KEY`, inode/runtime flag handling, metadata reservation helpers (`btrfs_block_rsv_add/release`), compression helpers, and root/path traversal.
- Integration role: bridges persistent xattr storage and in-memory inode state. `iterate_object_props()` scans xattr items in the fs tree, filters by prefix and hashed handlers, then invokes a callback to apply values. Inheritance copies extractable parent properties into new child inodes.
- Risks: `btrfs_set_prop()` performs xattr write before `apply()`, then rolls back on apply failure; rollback failure is ignored. The inheritance path assumes current callers reserve one metadata item and notes this will need revision if more inheritable properties are added. Hash lookup narrows candidates but exact name matching is still required.
- Study notes: the handler abstraction is narrow but extensible; adding a new property means extending `prop_handlers[]`, implementing storage/application semantics, and revisiting reservation assumptions.

## `sources/bpf-next/fs/btrfs/props.h`
- Purpose: public declarations for the property subsystem.
- Important symbols: initialization via `btrfs_props_init()`, property mutation/validation via `btrfs_set_prop()`, `btrfs_validate_prop()`, `btrfs_ignore_prop()`, inode-load path via `btrfs_load_inode_props()`, and inheritance via `btrfs_inode_inherit_props()`.
- Dependencies/config: forward declarations for inode/path/transaction types; includes `linux/types.h` and `linux/compiler_types.h` for `__init`.
- Integration role: used by inode/xattr/creation paths to keep property handling centralized.
- Risks/study notes: the API exposes validation and ignore checks separately, so callers must preserve the expected call ordering documented in `props.c`.

## `sources/bpf-next/fs/btrfs/qgroup.c`
- Purpose: main quota-group implementation for Btrfs, covering mode selection, on-disk config I/O, relation management, live accounting, reservations, subtree tracing, rescan, inheritance, and simple-quota (`squota`) support.
- Important symbols/config: `btrfs_qgroup_mode()` selects `DISABLED`, `FULL`, or `SIMPLE`; runtime flags such as `BTRFS_QGROUP_RUNTIME_FLAG_CANCEL_RESCAN` and `...NO_ACCOUNTING` gate behavior; in-memory qgroups live in `fs_info->qgroup_tree`; dirty extent accounting flows through `btrfs_qgroup_extent_record` stored in the delayed-refs xarray.
- Config read/write path: `btrfs_read_qgroup_config()` populates qgroups and relations from the quota tree, syncs sysfs, and resumes rescans if needed; `update_qgroup_*_item()` and `btrfs_run_qgroups()` persist dirty counters/limits/status; enable/disable paths create or remove the quota tree and carefully stage locking around transactions.
- Accounting path: tracing APIs (`btrfs_qgroup_trace_extent*`, `btrfs_qgroup_trace_leaf_items()`, `btrfs_qgroup_trace_subtree()`) mark metadata/data extents that may change ownership; commit-time `btrfs_qgroup_account_extents()` resolves old/new root sets with backref walks and updates `rfer`/`excl` counters via `qgroup_update_refcnt()` and `qgroup_update_counters()`.
- Reservation path: `qgroup_reserve()` enforces limits across a qgroup and all parents; data reservations are tracked in inode `io_tree` using `EXTENT_QGROUP_RESERVED`; metadata reservations distinguish `META_PREALLOC` vs `META_PERTRANS`, with conversion helpers to avoid underflow across enable/disable transitions.
- Relation/inheritance path: qgroups form DAG-like parent/member lists managed in rb-tree/list structures. `btrfs_add_qgroup_relation()`/`btrfs_del_qgroup_relation()` update both on-disk relation items and in-memory lists; `btrfs_qgroup_inherit()` handles snapshot/subvolume inheritance, including a quick path when parent exclusivity makes a full rescan unnecessary.
- Rescan path: `qgroup_rescan_init()`, `btrfs_qgroup_rescan_worker()`, and `qgroup_rescan_leaf()` rebuild counters by scanning extent items and resolving root ownership. The worker maintains a progress key and can clear the inconsistency flag only after a successful full pass.
- Special optimization: swapped-subtree tracking (`btrfs_qgroup_add_swapped_blocks()`, `btrfs_qgroup_trace_subtree_after_cow()`) avoids immediate full tracing during balance/relocation by deferring subtree accounting until later COW, using per-level rb-trees of swapped subtree roots.
- Dependencies: broad coupling to transactions, delayed refs, backrefs, extent I/O, tree walking, sysfs exposure, workqueues, and root/block-group state. Many paths depend on lock discipline between `qgroup_ioctl_lock`, `qgroup_lock`, `qgroup_rescan_lock`, transaction state, and tree locks.
- Risks: this file is concurrency-heavy and stateful. Incorrect lock ordering or missed cleanup can corrupt counters or deadlock. Many failure paths intentionally mark qgroups inconsistent instead of failing hard, shifting correctness recovery to rescan. Full accounting also depends on nuanced backref timing and commit-root vs current-root selection.
- Study notes: read in layers: mode/config, relation tree, tracing/accounting, then reservation logic. The core mental model is “reserve now, trace ownership changes, settle counters at commit or rescan.” Simple quota is much less precise and bypasses large parts of the full-accounting machinery.

## `sources/bpf-next/fs/btrfs/qgroup.h`
- Purpose: public data model and API surface for qgroups.
- Important symbols: runtime flags for rescan/accounting suppression; `BTRFS_QGROUP_DROP_SUBTREE_THRES_DEFAULT`; core structs `btrfs_qgroup_extent_record`, `btrfs_qgroup_swapped_block`, `btrfs_qgroup_rsv`, `btrfs_qgroup`, `btrfs_qgroup_list`, and `btrfs_squota_delta`; reservation-type enum `btrfs_qgroup_rsv_type`; mode enum `btrfs_qgroup_mode`.
- Data-model notes: `struct btrfs_qgroup` combines usage counters, limit fields, per-type reservations, relation lists, dirty/iterator state, transient refcount fields for accounting passes, and a sysfs kobject. `struct btrfs_qgroup_extent_record` stores delayed-ref accounting metadata, especially `old_roots` and deferred data-reservation release.
- Integration role: declares all user-visible qgroup entry points for enable/disable, relation management, accounting, rescan, reservations, subtree swap tracking, and simple-quota deltas.
- Dependencies/config: includes kernel containers/locking types and `uapi/linux/btrfs_tree.h`; some APIs are test-gated by `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`.
- Risks/study notes: comments here are valuable design documentation, especially the three-phase model (reserve/trace/account) and the delayed subtree-tracing optimization used by balance.

## `sources/bpf-next/fs/btrfs/raid-stripe-tree.c`
- Purpose: implementation of the RAID stripe tree, a mapping from logical extents to per-stripe physical locations for supported RAID/DUP data profiles.
- Important symbols: `btrfs_insert_one_raid_extent()` materializes one `btrfs_stripe_extent` item from a `btrfs_io_context`; `btrfs_insert_raid_extent()` drains an ordered extent’s `bioc_list`; `btrfs_get_raid_extent_offset()` resolves a logical address and stripe/devid to a physical offset; `btrfs_delete_raid_extent()` removes or trims stripe-extent items when logical ranges disappear; `btrfs_partially_delete_raid_extent()` rewrites shortened items.
- Dependencies/config: gated by `btrfs_fs_incompat(fs_info, RAID_STRIPE_TREE)` and presence of `fs_info->stripe_root`; consults `btrfs_need_stripe_tree_update()` via chunk-map lookup to skip unsupported profiles; uses Btrfs item search/insert/delete helpers and on-disk accessors for `btrfs_stripe_extent`/`btrfs_raid_stride`.
- Integration role: keeps stripe metadata synchronized with allocation and deletion paths, and provides lookup support for IO/bio splitting when a logical range spans non-contiguous physical mappings. `print-tree.c` also knows how to print `BTRFS_RAID_STRIPE_KEY` items.
- Risks: deletion logic is case-heavy and mutates items by delete-and-reinsert; correctness depends on careful handling of leaf splits (`btrfs_duplicate_item()` refresh) and partial overlap math (`frontpad`, left/right truncation, hole punching). Lookup returns `-ENODATA` for missing devid/profile matches and shortens `*length` when a contiguous bio must be split.
- Study notes: item key layout is `objectid = logical start`, `offset = logical length`; payload is a variable-length array of `btrfs_raid_stride`, one per stripe. The code assumes logically contiguous extents may still require IO splitting if physical layout changes across adjacent items.

## `sources/bpf-next/fs/btrfs/raid-stripe-tree.h`
- Purpose: public declarations and small inline helpers for RAID stripe tree support.
- Important symbols: `BTRFS_RST_SUPP_BLOCK_GROUP_MASK` defines supported data profiles; exported APIs are `btrfs_delete_raid_extent()`, `btrfs_get_raid_extent_offset()`, and `btrfs_insert_raid_extent()`, plus test-only `btrfs_insert_one_raid_extent()`.
- Inline helpers: `btrfs_need_stripe_tree_update()` gates stripe-tree maintenance to data block groups with supported profiles and the `RAID_STRIPE_TREE` incompat bit set; `btrfs_num_raid_stripes()` derives payload arity from item size.
- Dependencies/config: includes `uapi/linux/btrfs_tree.h`, `fs.h`, and `accessors.h`; behavior is tightly tied to on-disk stripe-item encoding.
- Integration role: shared utility layer for allocation, ordered-extent completion, and physical-offset lookup code paths.
- Risks/study notes: `btrfs_num_raid_stripes()` is pure size division, so callers must ensure item sizes are valid multiples of `struct btrfs_raid_stride`.
