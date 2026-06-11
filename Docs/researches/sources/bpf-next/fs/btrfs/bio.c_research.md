# Research: sources/bpf-next/fs/btrfs/bio.c

Source group: `group-003529-4bbd24fc49cd`
Grouped report: `Docs/researches/groups/group-003529-4bbd24fc49cd_research.md`

## `sources/bpf-next/fs/btrfs/bio.c`
Purpose: Btrfs high-level bio submission/completion path. It maps logical I/O to devices/stripes, handles splitting, checksums, async submission, mirrored/parity writes, data-read verification, read repair, repair writes, zone-append handling, and bioset lifecycle.

Important symbols and flow:
- `btrfs_bio_init()` / `btrfs_bio_alloc()` initialize the Btrfs wrapper around `struct bio`.
- `btrfs_submit_bbio()` loops over `btrfs_submit_chunk()` until the whole logical bio is mapped/submitted. Chunking occurs when mapping length or zone-append constraints are smaller than bio length.
- `btrfs_split_bio()` creates clone bios for chunking, preserving ordered-extent state and status aggregation via `pending_ios`.
- `btrfs_bio_end_io()` collapses split-bio completion into the original bio and preserves first error status.
- Read path:
  - `btrfs_submit_chunk()` preloads checksums with `btrfs_lookup_bio_sums()`.
  - `simple_end_io_work()` / `btrfs_raid56_end_io()` call `btrfs_check_read_bio()` for data reads.
  - `btrfs_check_read_bio()` validates checksums sector-by-sector and triggers repair reads.
- Repair path:
  - `repair_one_sector()` allocates repair bios against alternate mirrors.
  - `btrfs_end_repair_bio()` retries mirrors until checksum-valid data is found, then rewrites bad copies via `btrfs_repair_io_failure()`.
  - `struct btrfs_failed_bio` tracks outstanding repair attempts.
- Write path:
  - `btrfs_bio_csum()` computes metadata/data checksums.
  - `should_async_write()` and `btrfs_wq_submit_bio()` offload expensive checksum+submit work to worker threads when appropriate.
  - `btrfs_submit_bio()` handles single-device I/O, RAID56 parity operations, or mirrored writes via clones.
- Device submission:
  - `btrfs_submit_dev_bio()` validates device state, handles zone-append opcode rewriting, updates read stats, and submits via direct submit or blkcg punt.
- Init/teardown:
  - `btrfs_bioset_init()` / `btrfs_bioset_exit()` manage biosets and the failed-bio mempool.

Dependencies and integration:
- Depends on block layer `bio` APIs, biosets/mempools/workqueues, and Btrfs mapping/raid/zoned/checksum helpers such as `btrfs_map_block`, `raid56_parity_*`, `btrfs_lookup_bio_sums`, `btree_csum_one_bio`, `btrfs_csum_one_bio`, `btrfs_use_zone_append`.
- Integrates with ordered extents, filesystem device stats, scrub/dev-replace, RAID stripe tree search, and cgroup-aware submission.

Risks and tricky behavior:
- Split-bio completion is subtle: clone bios use `private` to point at the original bio, and `pending_ios` plus atomic first-error capture must remain balanced.
- Read repair assumes inode-backed data I/O; metadata integrity is delegated to callers.
- Zone append rewrites sector/opcode at submission time, so `orig_physical` / `orig_logical` handling is critical for checksums and ordered extents.
- Async checksum mode changes execution context and completion ordering; `async_csum` waits in `btrfs_bio_end_io()`.
- Repair reads iterate mirrors and may perform writeback to all other mirrors once one good copy is found; that logic is correctness-sensitive for RAID redundancy.
- The code differentiates Btrfs op classes (`BTRFS_MAP_WRITE`) from raw block ops (`REQ_OP_*`); changes must preserve both layers’ semantics.

Study notes:
- Follow the lifecycle of one `btrfs_bio`: alloc/init -> `btrfs_submit_chunk()` -> mapping/split/csum -> lower-level submit -> workqueue endio -> checksum/repair -> `btrfs_bio_end_io()`.
- Keep three paths distinct: single-mirror fast path, mirrored write cloning, and RAID56 parity path.
- The `saved_iter` fields are central for read verification/repair because endio walks the original block boundaries, not just current iterator state.
