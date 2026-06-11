## `sources/bpf-next/fs/btrfs/scrub.c`

Purpose: implements Btrfs device scrub and device-replace data copy/repair. The file scans device extents, maps them back to logical block-group/chunk layout, reads stripe-sized windows, verifies data and metadata, retries from alternate mirrors, repairs readable sectors, updates per-device/fs scrub statistics, and exposes pause/cancel/progress control. It also handles superblock verification separately and has special paths for zoned devices and RAID56 parity regeneration.

Important symbols/configuration:
- `SCRUB_STRIPES_PER_GROUP`, `SCRUB_GROUPS_PER_SCTX`, `SCRUB_TOTAL_STRIPES`: batch sizing and in-flight memory/IO limits for the scrub pipeline.
- `struct scrub_sector_verification`: per-sector verification payload, dual-used for data checksum pointers or metadata generation.
- `struct scrub_stripe`: core work unit for one `BTRFS_STRIPE_LEN` logical range. Tracks folios, per-sector metadata, logical/physical placement, mirror number, packed state bitmaps, pending IO, repair completion, and optional stripe checksum storage.
- `struct scrub_ctx`: top-level scrub session state, including stripe pool, reusable btree paths, cancellation, zoned write-pointer tracking, stats, and lifetime refcounting.
- `IMPLEMENT_SCRUB_BITMAP_OPS(...)`: generates packed bitmap helpers for extent coverage, metadata classification, and error classes. This is central to the design: scrub state is mostly bitmap-driven.
- Verification path: `scrub_verify_one_metadata()`, `scrub_verify_one_sector()`, `scrub_verify_one_stripe()`.
- Read/repair path: `scrub_submit_initial_read()`, `scrub_read_endio()`, `scrub_stripe_read_repair_worker()`, `scrub_stripe_submit_repair_read()`.
- Writeback path: `scrub_write_sectors()`, `scrub_submit_write_bio()`, `scrub_write_endio()`.
- Mapping/enumeration path: `scrub_find_fill_first_stripe()`, `queue_scrub_stripe()`, `scrub_simple_mirror()`, `scrub_simple_stripe()`, `scrub_raid56_parity_stripe()`, `scrub_stripe()`, `scrub_chunk()`, `scrub_enumerate_chunks()`.
- Public entry/control: `btrfs_scrub_dev()`, `btrfs_scrub_pause()`, `btrfs_scrub_continue()`, `btrfs_scrub_cancel()`, `btrfs_scrub_cancel_dev()`, `btrfs_scrub_progress()`.

Dependencies visible in this file:
- Heavy dependence on Btrfs core internals: extent tree/csum tree lookup, chunk/block-group mapping, backref walking, device replace state, RAID56 recovery, zoned-device helpers, transaction/block-group state changes, and submit-bio wrappers.
- Linux kernel primitives: folios/pages, bios, workqueues, waitqueues, refcounts, atomics, ratelimits, completions, bitmap ops, and freezer/signal checks.
- `scrub.h` provides the exported API; `fs_info->scrub_*` fields and `btrfs_scrub_progress` are assumed to be defined elsewhere.

Integration role:
- This is the operational engine behind Btrfs scrub and device replace. `btrfs_scrub_dev()` acquires the target device, workers, and scrub context; verifies superblocks; enumerates device extents through the committed dev tree; freezes/RO-protects block groups as needed; then dispatches per-profile scrubbing.
- Profile-specific integration is explicit: mirrored profiles go through `scrub_simple_mirror()`, striped RAID0/10 through `scrub_simple_stripe()`, and RAID56 parity stripes through the older parity-aware path plus cached parity regeneration.
- For device replace, the same machinery is reused, but repaired/good data is written to the target device, with extra synchronization for zoned devices and block-group RO handling.

Risks and sharp edges visible in code:
- Concurrency is complex: pause/cancel/freezer interaction, workqueue completion, `pending_io`, `repair_wait`, and context refcounting are all intertwined. Bugs here would likely be hangs or use-after-free.
- Correctness depends on precise logical/physical/mirror mapping. Functions like `get_raid56_logic_offset()` and `scrub_find_fill_first_stripe()` are critical and easy to get wrong for boundary cases.
- Metadata verification assumes full tree blocks fit within the stripe or warns and skips verification when crossing boundaries; old misaligned filesystems get weaker coverage.
- Device-replace and zoned handling add nontrivial write-pointer state and RO synchronization; partial failure could leave copy progress or repair semantics inconsistent.
- Error accounting/reporting mixes per-sector and per-tree-block logic; generation errors are normalized specially when updating device stats.
- Packed bitmap helpers assume `nr_sectors <= BITS_PER_LONG` for some operations; the file enforces this indirectly through stripe/block-size assumptions and assertions.

Study notes:
- Read this as a pipeline: enumerate dev extents -> derive populated scrub stripes -> initial read -> verify -> retry other mirrors -> optional writeback -> stats/reporting.
- The stripe object is the core abstraction. Most of the file’s behavior is encoded by bitmap transitions on `scrub_stripe`.
- The design intentionally splits “what logical sectors exist and how to verify them” from “how to read/write them on a given profile”.
- `btrfs_scrub_dev()` is the best top-down entry for control flow; `scrub_stripe_read_repair_worker()` is the best entry for per-stripe repair semantics.

## `sources/bpf-next/fs/btrfs/scrub.h`

Purpose: small public header declaring the scrub control API for the rest of Btrfs.

Important symbols/configuration:
- `btrfs_scrub_dev(...)`: main entry to start scrub or device-replace copying on a device/range, optionally readonly, and optionally returning `btrfs_scrub_progress`.
- `btrfs_scrub_pause(...)`, `btrfs_scrub_continue(...)`: global pause/resume hooks.
- `btrfs_scrub_cancel(...)`: cancel all running scrub work for an fs.
- `btrfs_scrub_cancel_dev(...)`: cancel scrub for one device.
- `btrfs_scrub_progress(...)`: snapshot active progress for one device.

Dependencies:
- Only forward declarations of `struct btrfs_fs_info`, `struct btrfs_device`, and `struct btrfs_scrub_progress`, plus kernel `u64`/`bool` types through `<linux/types.h>`.

Integration role:
- Defines the interface boundary between scrub implementation and callers elsewhere in Btrfs. The header is intentionally narrow; all policy and mechanics live in `scrub.c`.

Risks:
- API is stateful and tied to internal fs/device lifecycle; callers must expect runtime errors like “not connected”, “in progress”, or cancel/pause races as implemented in `scrub.c`.
- The header does not document locking or context requirements, so correct use depends on reading the implementation/call sites.

Study notes:
- This header is purely declarative. To understand semantics, read `btrfs_scrub_dev()` and the cancel/pause helpers in `scrub.c`.
