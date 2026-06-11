## `sources/bpf-next/fs/btrfs/space-info.c`
Purpose: core Btrfs space-accounting and reclaim implementation. It owns reservation flow for metadata/data, ticket-based waiting, async/preemptive reclaim, chunk sizing, zoned reclaim paths, and periodic block-group reclaim decisions.

- Important symbols:
  `struct reserve_ticket` tracks blocked reservations (`bytes`, `error`, `steal`, waitqueue, lock).
  `calc_chunk_size()` / `calc_effective_data_chunk_size()` derive logical chunk sizes, with zoned mode forcing `zone_size`.
  `btrfs_init_space_info()`, `create_space_info()`, `init_space_info()` build `space_info` instances for SYSTEM/METADATA/DATA and optional zoned sub-groups.
  `reserve_bytes()` is the central allocator path; `btrfs_reserve_metadata_bytes()` and `btrfs_reserve_data_bytes()` are public wrappers.
  `btrfs_try_granting_tickets()` rechecks queued reservations when counters change.
  `flush_space()` is the reclaim state machine dispatcher across delayed items/refs, delalloc, chunk alloc, transaction commit, zone reset/reclaim.
  `do_async_reclaim_metadata_space()` / `do_async_reclaim_data_space()` implement normal async reclaim loops; `btrfs_preempt_reclaim_metadata_space()` does background pressure relief before hard ENOSPC.
  `calc_available_free_space()`, `check_can_overcommit()`, `btrfs_can_overcommit()` encode metadata overcommit policy.
  `do_reclaim_sweep()` and reclaim-threshold helpers drive periodic background block-group relocation.
- Dependencies visible here:
  relies on `btrfs_space_info` accounting API from `space-info.h`, transaction helpers, delayed inode/refs/data flushing, chunk allocator, block-group lists, zoned helpers, sysfs registration, and tracepoints.
- Integration role:
  this is the coordination layer between reservation callers, block reserves, chunk allocation, transaction lifecycle, reclaim workers, zoned-space reuse, and sysfs-visible allocation state.
- Risks:
  lock ordering is critical (`space_info->lock`, block-group locks, ticket locks, wait queues); bugs can leak `bytes_may_use` or strand tickets.
  Overcommit logic is metadata-only and intentionally pessimistic/heuristic; mixed/data cases bypass it.
  Reclaim behavior differs significantly in zoned mode (`RECLAIM_ZONES`, `RESET_ZONES`, subgroup handling).
  Ticket cancellation on signal must remove the ticket before reclaim grants it, otherwise accounting leaks occur.
- Study notes:
  the large header comment is the design map; read it first.
  Follow the counter transitions: `bytes_may_use -> bytes_reserved -> bytes_used`.
  The reclaim loops advance by `enum btrfs_flush_state` ordering from the header and reset when `tickets_id` changes, which is the file’s notion of “progress”.

## `sources/bpf-next/fs/btrfs/space-info.h`
Purpose: declaration layer for Btrfs space-info objects, reservation/reclaim enums, and inline accounting helpers.

- Important symbols/configuration:
  `enum btrfs_reserve_flush_enum` defines reservation aggressiveness, including no-flush, limited reclaim, full reclaim, data-specific reclaim, and emergency bypass.
  `enum btrfs_flush_state` defines reclaim-machine ordering; comments note order matters for metadata reclaim.
  `enum btrfs_space_info_sub_group` names zoned sub-groups (`DATA_RELOC`, `TREELOG`), but `BTRFS_SPACE_INFO_SUB_GROUP_MAX` is `1`, so only one sub-group slot exists.
  `struct btrfs_space_info` is the central accounting object: totals, used/pinned/reserved/may_use, readonly and zone-unusable bytes, reclaim knobs/counters, ticket queues, block-group lists, sysfs objects, and reclaim-mode booleans.
  `DECLARE_SPACE_INFO_UPDATE(...)` generates checked inline mutators for `bytes_may_use`, `bytes_pinned`, and `bytes_zone_unusable`, including tracepoints and underflow WARNing.
  `btrfs_space_info_used()` defines the canonical “used” sum with optional `bytes_may_use`.
- Dependencies visible here:
  kernel locking/list/kobject/wait/rwsem infrastructure, trace events, RAID-type constants from `volumes.h`.
- Integration role:
  this header fixes the accounting ABI used by reservation code, reclaim workers, block-group management, sysfs export, and tracing.
- Risks:
  `btrfs_space_info_used()` requires the caller to hold `s_info->lock`; misuse would silently race.
  The update macros saturate underflow to zero after `WARN_ON`, which avoids wrap but can mask earlier accounting corruption.
  The sub-group max of `1` is easy to miss when reading subgroup enum values.
- Study notes:
  understand `bytes_used`, `bytes_reserved`, `bytes_may_use`, and `bytes_pinned` separately; most higher-level behavior in `space-info.c` is just moving bytes among these fields.

## `sources/bpf-next/fs/btrfs/subpage.c`
Purpose: implementation of subpage state tracking when Btrfs sectors or metadata blocks are smaller than the folio size. It adds per-sector bitmaps for folio status and lock state.

- Important symbols:
  `btrfs_attach_folio_state()` / `btrfs_detach_folio_state()` manage `folio->private` attachment for subpage-aware folios.
  `btrfs_alloc_folio_state()` sizes the bitmap array as `btrfs_bitmap_nr_max * sectors-per-folio`.
  `btrfs_folio_inc_eb_refs()` / `btrfs_folio_dec_eb_refs()` protect metadata folio-private lifetime during extent-buffer attach/detach.
  `subpage_calc_start_bit` and `btrfs_subpage_clamp_range()` normalize sector-range operations into bitmap offsets.
  `btrfs_folio_end_lock()`, `btrfs_folio_set_lock()`, and `btrfs_folio_end_lock_bitmap()` bridge ordinary folio locking with subpage-range locking.
  `btrfs_subpage_set_*`, `clear_*`, `test_*` implement per-range status for `uptodate`, `dirty`, `writeback`, `ordered`, `checked`.
  `IMPLEMENT_BTRFS_PAGE_OPS` generates generic data-folio and metadata-extent-buffer wrappers that fall back to normal folio flags when subpage mode is inactive.
  `btrfs_subpage_clear_and_test_dirty()` and `btrfs_meta_folio_clear_and_test_dirty()` are important writeback helpers.
- Dependencies visible here:
  folio/page APIs, atomic and bitmap primitives, `btrfs_inode.h` inode typing, logging helpers from `messages.h`, and subpage policy from `subpage.h`.
- Integration role:
  this code lets Btrfs keep sector-granular state on a larger folio, especially for metadata-on-subpage systems where page lock granularity is too coarse.
- Risks:
  mixed use of folio lock plus bitmap/atomic state is subtle; the code explicitly handles pages locked via plain `lock_page()` with zero subpage lock bits.
  Metadata support is intentionally constrained: no large folios for metadata, metadata cannot cross 64K page boundaries, and some flags (`ordered`, `checked`, `locked`) are transitional/deprecated per comments.
  Writeback correctness depends on not clearing TOWRITE too early when a folio remains dirty.
- Study notes:
  the overview comment explains why Btrfs stops relying on page lock granularity for metadata.
  Focus on the bitmap layout and the wrapper macros; much of the file is generated patterns over the same per-sector state model.

## `sources/bpf-next/fs/btrfs/subpage.h`
Purpose: public declarations and inline policy helpers for Btrfs subpage support.

- Important symbols/configuration:
  anonymous enum `btrfs_bitmap_nr_*` defines bitmap lanes: `uptodate`, `dirty`, `writeback`, `ordered`, `checked`, `locked`; comments explain lifecycle and planned deprecation for some flags.
  `struct btrfs_folio_state` stores the spinlock plus either metadata `eb_refs` or data `nr_locked`, followed by a flexible bitmap array.
  `enum btrfs_folio_type` distinguishes metadata vs data handling.
  `btrfs_meta_is_subpage()` decides metadata subpage mode via `nodesize < PAGE_SIZE`.
  `btrfs_is_subpage()` decides general subpage mode via `sectorsize < folio_size(folio)` and asserts mapped folios belong to data inodes.
  `DECLARE_BTRFS_SUBPAGE_OPS` publishes the large family of `subpage`, `folio`, `folio_clamp`, and `meta_folio` helpers.
  `btrfs_folio_clamp_finish_io()` is a compact cleanup helper for error paths.
- Dependencies visible here:
  kernel spinlock/atomic/sizes APIs and Btrfs inode types.
- Integration role:
  provides the API contract consumed by extent I/O, metadata I/O, and writeback code when operating on sectors smaller than folios.
- Risks:
  callers must choose the right helper family: `subpage_*` assumes attached state and in-folio range; `folio_*` handles mixed cases; metadata must use `meta_folio_*`.
  `btrfs_is_subpage()` asserts mapped folios are data inodes, so misuse on mapped metadata folios would be a correctness bug.
- Study notes:
  the comments define the intended call-site contract; those distinctions matter more than the prototypes themselves.

## `sources/bpf-next/fs/btrfs/super.c`
Purpose: Btrfs superblock, mount/remount, option parsing, statfs, freeze/unfreeze, control-device ioctl, and module init/exit implementation.

- Important symbols/configuration:
  `struct btrfs_fs_context` stores parsed mount/reconfigure state: subvolume selectors, compression, thread pool, commit interval, metadata ratio, mount options.
  `btrfs_fs_parameters[]` defines the fs_context parameter table and mount-option ABI, including compatibility aliases like `norecovery` and deprecated `usebackuproot`.
  `btrfs_parse_compress()` and `btrfs_parse_param()` translate option strings into `mount_opt`, compression type/level, and per-mount settings.
  `btrfs_check_options()` validates combinations, especially RO-only rescue options and free-space-tree constraints.
  `btrfs_set_free_space_cache_settings()` derives runtime free-space-cache mode from sectorsize, zoned mode, on-disk state, and explicit options.
  `btrfs_fill_super()`, `btrfs_get_tree_super()`, `btrfs_get_tree_subvol()`, `mount_subvol()` implement new-mount-API mounting, superblock reuse, and subvolume-root selection.
  `btrfs_reconfigure()`, `btrfs_remount_ro()`, `btrfs_remount_rw()` handle remount transitions, including discard, async reclaim work cancellation, cleaner interactions, and thread-pool resizing.
  `btrfs_statfs()` computes `df`-visible capacity using space_info totals, device free-space simulation (`btrfs_calc_avail_data_space()`), and metadata exhaustion heuristics.
  `btrfs_sync_fs()`, `btrfs_freeze()`, `btrfs_unfreeze()` integrate with VFS sync/freeze semantics.
  `btrfs_control_ioctl()` backs `/dev/btrfs-control` admin ioctls.
  `mod_init_seq[]` centralizes subsystem/module initialization ordering and rollback.
- Dependencies visible here:
  extensive ties to core Btrfs subsystems: open/close ctree, transactions, compression, discard, qgroups, scrub, dev-replace, zoned mode, tests, free-space cache, extent-map shrinker, and VFS fs_context/super_operations APIs.
- Integration role:
  this is the top-level integration point between VFS mount/remount/lifecycle hooks and the rest of the Btrfs subsystem.
- Risks:
  mount/remount behavior is intentionally compatibility-heavy; `ro` handling for subvolume mounts is subtle and explained in the long comment near `btrfs_reconfigure_for_mount()`.
  Option parsing has many coupled toggles (`compress` vs `datacow`/`datasum`, `space_cache` vs `free_space_tree`, discard modes); bad changes easily break user-visible mount ABI.
  `btrfs_statfs()` is heuristic, especially around metadata exhaustion and mixed profiles.
  Freeze/unfreeze superblock validation can turn unexpected external device changes into filesystem error state.
- Study notes:
  read in layers: parameter tables, `btrfs_parse_param()`, mount tree setup, remount paths, then `statfs`.
  The long comment about old vs new mount API is essential for understanding why subvolume mounts may trigger internal reconfiguration.

## `sources/bpf-next/fs/btrfs/super.h`
Purpose: small public header for superblock-related helpers and exported functions.

- Important symbols:
  declarations for `btrfs_check_options()`, `btrfs_sync_fs()`, `btrfs_get_subvol_name_from_objectid()`, `btrfs_set_free_space_cache_settings()`.
  `btrfs_sb()` is the standard typed accessor from `struct super_block` to `struct btrfs_fs_info`.
  `btrfs_set_sb_rdonly()` / `btrfs_clear_sb_rdonly()` update both VFS `SB_RDONLY` and Btrfs internal `BTRFS_FS_STATE_RO`.
- Dependencies visible here:
  VFS `super_block` and Btrfs filesystem-state bits from `fs.h`.
- Integration role:
  provides the tiny cross-file interface for superblock state transitions and option validation.
- Risks:
  the read-only helpers intentionally mutate both VFS and Btrfs state; callers must use them instead of flipping only `sb->s_flags`.
- Study notes:
  despite its size, this header encodes an important invariant: VFS RO state and Btrfs internal RO bit must move together.
