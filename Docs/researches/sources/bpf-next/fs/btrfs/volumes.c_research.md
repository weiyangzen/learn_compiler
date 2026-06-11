# Research: sources/bpf-next/fs/btrfs/volumes.c

Source group: `group-003549-c204317d700c`
Grouped report: `Docs/researches/groups/group-003549-c204317d700c_research.md`

## `sources/bpf-next/fs/btrfs/volumes.c`

- **Purpose:** Central Btrfs volume/device management implementation. It owns RAID/profile metadata (`btrfs_raid_array`), device discovery/open/close, chunk/device-extent allocation and teardown, logical-to-physical block mapping, balance/shrink/relocate flows, seed/sprout handling, and device statistics persistence.

- **Important symbols/configuration:** `struct btrfs_io_geometry` carries transient mapping decisions for `btrfs_map_block()`. `btrfs_raid_array[]` is the profile capability table used throughout allocation, validation, redundancy, and naming helpers. `DEFINE_MUTEX(uuid_mutex)` and the comments above it define the lock hierarchy for global/per-fs device state. `struct alloc_chunk_ctl` drives chunk creation policy, with separate regular vs zoned initializers. `CONFIG_BTRFS_EXPERIMENTAL` gates alternative read policies (`RR`, preferred devid).

- **Device lifecycle paths:** `alloc_fs_devices()`, `btrfs_alloc_device()`, `device_list_add()`, `btrfs_scan_one_device()`, `btrfs_open_one_device()`, `btrfs_close_one_device()`, `btrfs_rm_device()`, `btrfs_init_new_device()`, and seed-specific helpers (`btrfs_init_sprout()`, `btrfs_setup_sprout()`, `btrfs_finish_sprout()`) manage discovery, mount-time assembly, add/remove, and sprouting. Stale registration cleanup is explicit via `btrfs_free_stale_devices()`/`btrfs_forget_devices()`.

- **Chunk/extents management:** `find_free_dev_extent()` searches the committed device tree plus pending in-memory allocations; `btrfs_find_hole_in_pending_extents()` and zoned helpers prevent double allocation. `btrfs_create_chunk()`, `btrfs_chunk_alloc_add_chunk_item()`, `btrfs_remove_chunk()`, `btrfs_remove_dev_extents()`, and `btrfs_shrink_device()` are the core chunk/block-group/device-extent mutation pipeline. `btrfs_update_per_profile_avail()` computes per-profile estimated free capacity, falling back to `U64_MAX` on zoned/error paths.

- **Logical mapping / I/O routing:** `btrfs_find_chunk_map[_nolock]()`, `btrfs_get_chunk_map()`, `btrfs_add_chunk_map()`, and `btrfs_remove_chunk_map()` maintain the in-memory RB tree of logical chunk maps. `btrfs_map_block()` is the main mapping entry point; it dispatches to RAID-specific helpers (`map_blocks_raid0/1/10/56`, `map_blocks_dup`, `map_blocks_single`) and integrates device-replace duplication via `handle_ops_on_dev_replace()`. `btrfs_map_discard()` derives discard stripes, excluding RAID56.

- **Balance/relocation role:** This file persists balance state (`insert_balance_item()`, `del_balance_item()`), restores it (`btrfs_recover_balance()`), filters chunks (`should_balance_chunk()` and filter helpers), runs the main balance engine (`__btrfs_balance()`/`btrfs_balance()`), and performs relocation/removal (`btrfs_relocate_chunk()`, `btrfs_relocate_sys_chunks()`). Paused/canceled balance states interact with the filesystem-wide exclusive-operation state.

- **Mount-time metadata ingestion/verification:** `btrfs_read_sys_array()` loads system chunks from the superblock array; `btrfs_read_chunk_tree()` then ingests device items and chunk items from the chunk tree. `read_one_dev()` and `read_one_chunk()` populate in-memory device and chunk-map state, including degraded-mode missing-device synthesis. `btrfs_verify_dev_extents()` cross-checks device extents against chunk maps; `btrfs_verify_dev_items()` ensures scanned devices were actually present in metadata.

- **Key dependencies visible here:** Heavily coupled to chunk/dev trees (`disk-io.h`, `extent-tree.h`, `block-group.h`, `raid-stripe-tree.h`), transactions (`transaction.h`), device replace (`dev-replace.h`), zoned mode (`zoned.h`), scrub/relocation (`scrub.h`, `relocation.h`), sysfs/uevents (`sysfs.h`), and ioctl-facing structs (`ioctl.h`). Many helpers assume filesystem-global state from `struct btrfs_fs_info`.

- **Concurrency/integration notes:** Correctness depends on the documented lock order: `uuid_mutex` -> `device_list_mutex` -> `chunk_mutex`, with special handling to avoid deadlocks during tree COW and block-device open/close. RCU protects device names and many device-list traversals. Several routines explicitly coordinate with device replace, reclaim/delete-unused-block-groups, scrub pause/cancel, and transaction commit phases.

- **Risks:** This is high-risk stateful code: mixed RCU/mutex/rwsem usage, mount vs scan races, update ordering between in-memory chunk maps and on-disk items, degraded-mode missing-device synthesis, and different regular vs zoned allocation semantics. RAID56 and remap-tree paths add special-case length/mirror handling. Bugs here can manifest as silent mis-mapping, false ENOSPC, unsafe writable degraded mounts, or deadlocks.

- **Study notes:** Read in this order for comprehension: `btrfs_raid_array` and flag/name helpers; locking comment block; device discovery/open paths; chunk-map RB-tree helpers; `btrfs_create_chunk()` + `btrfs_chunk_alloc_add_chunk_item()`; `btrfs_map_block()` and RAID-specific mapping helpers; then balance/relocation. Pay attention to where code uses committed tree state versus pending in-memory allocation state, because many safety checks hinge on that distinction.
