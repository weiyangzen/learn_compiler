## `sources/bpf-next/fs/btrfs/raid56.c`
- Purpose: core RAID5/RAID6 data path for Btrfs. It manages full-stripe write assembly, read/modify/write (RMW), degraded read recovery, parity scrub/repair, stripe locking, and a small stripe-data cache.
- Important symbols/configuration: `RBIO_*` flag bits gate mergeability and cache state; `btrfs_raid_bio` is the central full-stripe state object; `BTRFS_STRIPE_HASH_TABLE_BITS` and `RBIO_CACHE_SIZE` size the stripe lock/cache structures; many `ASSERT_RBIO*` helpers emit rich diagnostics under `CONFIG_BTRFS_ASSERT`.
- Data model: `bio_paddrs[]` maps caller-owned bio pages, `stripe_pages[]`/`stripe_paddrs[]` map internally allocated pages, `stripe_uptodate_bitmap` tracks valid sectors, `error_bitmap` tracks failed sectors, and `dbitmap` tracks which vertical sectors actually contain user data to rewrite/scrub.
- Main flows: `raid56_parity_write()` builds an `rbio`, optionally plugs partial writes, then `rmw_rbio()` allocates parity/data pages, reads missing sectors if needed, verifies/rebuilds as needed, regenerates P/Q with `generate_pq_vertical*()`, and submits writes. `raid56_parity_recover()` marks failed sectors and drives `recover_rbio()`. Scrub uses `raid56_parity_alloc_scrub_rbio()`, `scrub_rbio()`, and `finish_parity_scrub()`.
- Dependencies: Linux block layer (`bio`, `submit_bio`, plugging), page APIs, RAID helpers (`xor_gen`, `raid6_call.gen_syndrome`, `raid6_*_recov`), Btrfs mapping/chunk metadata (`btrfs_io_context`, `btrfs_nr_parity_stripes()`), checksum lookup/verification, and Btrfs worker queues.
- Integration role: this is the bridge between logical Btrfs RAID56 IO and per-device bios. It also coordinates with device-replace logic through `replace_nr_stripes`/`replace_stripe_src`, and with scrub by allowing pre-cached data folios.
- Risks: locking is intricate (`cache_lock`, per-bucket hash lock, `bio_list_lock`, workqueue handoff, plug list ownership), so ordering bugs or stale cached pages would be serious. Recovery correctness depends on careful bitmap bookkeeping and csums. Scrub/rebuild paths must handle missing devices and RAID6 retry mirrors precisely.
- Visible study note: `recover_scrub_rbio()` uses `is_parity_stripe(faila/failb)`, but the macro in the header compares against sentinel values `RAID5_P_STRIPE`/`RAID6_Q_STRIPE` rather than in-rbio parity indexes like `nr_data` and `nr_data + 1`; that looks like a notable semantic mismatch worth checking in the wider tree.

## `sources/bpf-next/fs/btrfs/raid56.h`
- Purpose: public interface and layout contract for Btrfs RAID56 support.
- Important symbols/configuration: `enum btrfs_rbio_ops` distinguishes write, degraded read rebuild, and parity scrub; `struct btrfs_raid_bio` documents the full-stripe in-memory model and explains the split between caller bios and internal stripe pages.
- Key fields: geometry fields (`nr_pages`, `nr_sectors`, `nr_data`, `real_stripes`, `stripe_npages`, `stripe_nsectors`, `sector_nsteps`), synchronization (`hash_list`, `stripe_cache`, `bio_list_lock`, `plug_list`, `refs`, `io_wait`), and IO bookkeeping (`bio_paddrs`, `stripe_paddrs`, uptodate/error/csum bitmaps).
- Dependencies: Btrfs volume mapping types from `volumes.h`, Linux list/spinlock/bio/refcount/workqueue types, and page/folio abstractions referenced by function prototypes.
- Integration role: exposes the write/recover/scrub entry points, stripe hash table lifecycle, and scrub data prefill hook used elsewhere in Btrfs.
- Risks: `dbitmap` and `finish_pbitmap` are single-word bitmaps, so code relies on `stripe_nsectors <= BITS_PER_LONG`; that assumption is asserted in `alloc_rbio()`. The `is_parity_stripe()` macro uses sentinel constants, not stripe indexes, so callers must be very careful about which representation they hold.

## `sources/bpf-next/fs/btrfs/ref-verify.c`
- Purpose: debug-only in-memory verifier for extent/backref accounting. It builds and maintains an expected reference model and checks delayed-ref updates against it.
- Important symbols/configuration: `block_entry` is keyed by extent `bytenr`; each block tracks total refs, per-root refs (`root_entry`), detailed refs (`ref_entry`), and a history log (`ref_action`) with optional stack traces (`CONFIG_STACKTRACE`).
- Main logic: `btrfs_build_ref_tree()` walks the extent tree at mount time, parsing extent items and inline/shared refs via `process_extent_item()`/`process_leaf()` and populating rbtrees. `btrfs_ref_tree_mod()` then updates this model for delayed-ref actions (`BTRFS_ADD_DELAYED_EXTENT`, `BTRFS_ADD_DELAYED_REF`, `BTRFS_DROP_DELAYED_REF`) and sanity-checks reuse/drop cases.
- Dependencies: Btrfs extent-tree accessors, path walking, delayed-ref structures, tree locking helpers, mount options (`REF_VERIFY`), and Linux rbtree/list/spinlock/stacktrace APIs.
- Integration role: diagnostic guardrail for Btrfs debug builds. It is not part of normal runtime semantics; it helps catch mismatched ref updates, stale reallocation, missing roots, and impossible drop/add sequences.
- Risks: the model intentionally persists block history until unmount, so memory use can grow with filesystem activity. On any verification failure it clears the ref cache and disables `REF_VERIFY`, which avoids cascading noise but also stops further checking after the first detected inconsistency.
- Study notes: pay attention to the distinction between `generic_ref->ref_root` and `generic_ref->real_root`, because the verifier stores both the on-disk ref identity and the modifying root for diagnostics. Metadata and data refs are normalized differently depending on `parent`.

## `sources/bpf-next/fs/btrfs/ref-verify.h`
- Purpose: small debug-gated interface for reference verification.
- Important symbols/configuration: under `CONFIG_BTRFS_DEBUG`, exports `btrfs_build_ref_tree()`, `btrfs_ref_tree_mod()`, `btrfs_free_ref_cache()`, `btrfs_free_ref_tree_range()`, and `btrfs_init_ref_verify()`. Without debug, all become no-op inline stubs.
- Dependencies: `struct btrfs_fs_info`, `struct btrfs_ref`, Linux rbtree types, and `spin_lock_init()` when debug is enabled.
- Integration role: lets the rest of Btrfs call into ref verification unconditionally while compiling it out cheaply for non-debug builds.
- Risks/study notes: behavior differences are compile-time, not runtime. Any code relying on side effects from verification must tolerate the stubbed-out path completely.

## `sources/bpf-next/fs/btrfs/reflink.c`
- Purpose: implements reflink/clone and dedupe (`remap_file_range`) for Btrfs, including inline extent handling, extent sharing, metadata updates, page-cache invalidation, and sync semantics.
- Important symbols/configuration: `BTRFS_MAX_DEDUPE_LEN` chunks dedupe work to 16 MiB. `btrfs_clone()` is the core range walker/rewriter. `clone_copy_inline_extent()` and `copy_inline_to_page()` handle the special inline-extent cases that cannot always be shared by metadata-only replacement.
- Main flows: `btrfs_remap_file_range()` locks source/destination inodes and mmap semaphores, calls `btrfs_remap_file_range_prep()` to flush/wait ordered extents and validate constraints, then dispatches to `btrfs_extent_same()` for dedupe or `btrfs_clone_files()` for reflink. `btrfs_clone()` iterates source extent items, trims overlaps to the requested range, and either calls `btrfs_replace_file_extents()` for regular/prealloc extents or copies/installs inline extents.
- Dependencies: VFS remap helpers, Btrfs transactions, extent locking, ordered extent writeback, compression/decompression, delalloc reservation, inode update helpers, and fsync (`btrfs_sync_file`) for `O_SYNC`/`O_DSYNC`/`S_SYNC`.
- Integration role: this is the filesystem-specific backend behind clone/dedupe syscalls for Btrfs. It coordinates with checksum logging (`last_reflink_trans`), NO_HOLES behavior, send/dedupe exclusion on roots, and page-cache coherency after clone.
- Risks: inline extent handling is deadlock-sensitive and the comments explain several lock/writeback/transaction ordering hazards. Correctness depends on flushing NOCOW buffered writes before sharing extents, updating `i_size` early in some inline-copy cases, and invalidating page cache only after ordered extents complete.
- Study notes: the source-range walk is resilient to races with ordered extent completion by rechecking offsets and allowing repeated searches. The code distinguishes logical clone length `olen` from block-aligned `olen_aligned` so file size does not get spuriously rounded up.

## `sources/bpf-next/fs/btrfs/reflink.h`
- Purpose: public declaration for Btrfs’ reflink/dedupe entry point.
- Important symbols/configuration: `btrfs_remap_file_range()` matches the VFS remap-style signature and is the only exported interface here.
- Dependencies: only basic Linux types and `struct file`.
- Integration role: thin header consumed by higher-level Btrfs file operation code.
- Risks/study notes: no policy lives here; all behavioral constraints are implemented in `reflink.c`.
