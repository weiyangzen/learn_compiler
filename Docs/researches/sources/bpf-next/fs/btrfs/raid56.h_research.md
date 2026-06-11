# Research: sources/bpf-next/fs/btrfs/raid56.h

Source group: `group-003540-c63478bc0efb`
Grouped report: `Docs/researches/groups/group-003540-c63478bc0efb_research.md`

## `sources/bpf-next/fs/btrfs/raid56.h`
- Purpose: public interface and layout contract for Btrfs RAID56 support.
- Important symbols/configuration: `enum btrfs_rbio_ops` distinguishes write, degraded read rebuild, and parity scrub; `struct btrfs_raid_bio` documents the full-stripe in-memory model and explains the split between caller bios and internal stripe pages.
- Key fields: geometry fields (`nr_pages`, `nr_sectors`, `nr_data`, `real_stripes`, `stripe_npages`, `stripe_nsectors`, `sector_nsteps`), synchronization (`hash_list`, `stripe_cache`, `bio_list_lock`, `plug_list`, `refs`, `io_wait`), and IO bookkeeping (`bio_paddrs`, `stripe_paddrs`, uptodate/error/csum bitmaps).
- Dependencies: Btrfs volume mapping types from `volumes.h`, Linux list/spinlock/bio/refcount/workqueue types, and page/folio abstractions referenced by function prototypes.
- Integration role: exposes the write/recover/scrub entry points, stripe hash table lifecycle, and scrub data prefill hook used elsewhere in Btrfs.
- Risks: `dbitmap` and `finish_pbitmap` are single-word bitmaps, so code relies on `stripe_nsectors <= BITS_PER_LONG`; that assumption is asserted in `alloc_rbio()`. The `is_parity_stripe()` macro uses sentinel constants, not stripe indexes, so callers must be very careful about which representation they hold.
