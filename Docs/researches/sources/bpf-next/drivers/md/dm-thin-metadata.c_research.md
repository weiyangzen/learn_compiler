# Research: sources/bpf-next/drivers/md/dm-thin-metadata.c

Source group: `group-002083-15edfacdf5e2`
Grouped report: `Docs/researches/groups/group-002083-15edfacdf5e2_research.md`

## `sources/bpf-next/drivers/md/dm-thin-metadata.c`
Purpose: core metadata engine for device-mapper thin provisioning. It owns on-disk superblock layout, opens/formats metadata devices, manages transactional btrees/space maps, tracks thin devices, and exposes the metadata API used by the thin target.

Important symbols/configuration:
- `struct thin_disk_superblock` is the on-disk ABI: magic/version, transaction id, held snapshot root, two serialized space-map roots, mapping roots, block sizes, feature flags. `BUILD_BUG_ON(sizeof(...) > 512)` enforces atomic-sector write assumptions.
- `struct dm_pool_metadata` is the in-memory pool state: block manager, metadata/data space maps, blocking and non-blocking transaction managers, multiple `dm_btree_info` views, `root_lock`, `time`, roots, transaction id, reserve accounting, `fail_io` and `in_service`.
- `struct dm_thin_device` caches per-thin metadata state in memory, including `mapped_blocks`, creation/snapshot timestamps, and change/abort flags.
- `pack_block_time()` packs a 40-bit data block and 24-bit timestamp into the leaf value stored in mapping btrees; `unpack_block_time()` reverses it. Snapshot sharing logic depends on that 24-bit time field.
- `sb_validator` validates superblock blocknr/magic/checksum; `__superblock_all_zeroes()` distinguishes formatted vs empty metadata devices.
- `__setup_btree_details()` configures four btree views: full 2-level mapping tree, non-blocking lookup tree, top-level device-root tree, bottom-level mapping tree, plus the device-details tree.
- Transactions are bounded by `__begin_transaction()` and `__commit_transaction()`. Commit order is details writeback -> data space-map commit -> TM pre-commit -> cached space-map roots -> superblock write -> TM commit.
- Metadata snapshots use `held_root` in the live superblock to publish a copy of the superblock with referenced trees refcounted and space-map roots zeroed.

Dependencies:
- Persistent-data libraries: `dm-btree`, `dm-space-map`, `dm-space-map-disk`, `dm-transaction-manager`, `dm-block-manager`.
- Kernel block-device and synchronization primitives: `block_device`, rwsems, lists, workqueue-visible read-only toggles.
- Public API contract in `dm-thin-metadata.h`.

Integration role:
- Serves as the persistence layer behind `dm-thin.c`.
- Encapsulates device creation/deletion, snapshot creation, per-block mapping insert/remove/find, metadata snapshots for userspace, device resizing, and metadata state flags such as `THIN_METADATA_NEEDS_CHECK_FLAG`.

Risks:
- `pack_block_time()` only allocates 24 bits for time; very large transaction counts can wrap and intentionally accept imperfect shared-block detection.
- Several rollback/error paths set `fail_io`; once reopen-on-abort fails, only close remains valid.
- `__remove_range()` temporarily removes a thin’s mapping-root entry, mutates the sub-btree, then reinserts it; failures here are sensitive because refcounts and roots must stay coherent.
- Metadata close commits unless block manager is read-only; unexpected close paths can persist pending changes.

Study notes:
- Trace the lifecycle `dm_pool_metadata_open()` -> `__create_persistent_data_objects()` -> `__begin_transaction()` -> mutators -> `dm_pool_commit_metadata()` / `dm_pool_abort_metadata()`.
- Snapshot semantics are split between timestamp-based sharing detection and explicit btree/node refcounting via TM/space-map helpers.
- `pmd_write_lock()` marks the pool `in_service`; `pmd_write_lock_in_core()` intentionally avoids that for internal-only operations like commit.
