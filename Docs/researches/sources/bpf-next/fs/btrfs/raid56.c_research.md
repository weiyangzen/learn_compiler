# Research: sources/bpf-next/fs/btrfs/raid56.c

Source group: `group-003540-c63478bc0efb`
Grouped report: `Docs/researches/groups/group-003540-c63478bc0efb_research.md`

## `sources/bpf-next/fs/btrfs/raid56.c`
- Purpose: core RAID5/RAID6 data path for Btrfs. It manages full-stripe write assembly, read/modify/write (RMW), degraded read recovery, parity scrub/repair, stripe locking, and a small stripe-data cache.
- Important symbols/configuration: `RBIO_*` flag bits gate mergeability and cache state; `btrfs_raid_bio` is the central full-stripe state object; `BTRFS_STRIPE_HASH_TABLE_BITS` and `RBIO_CACHE_SIZE` size the stripe lock/cache structures; many `ASSERT_RBIO*` helpers emit rich diagnostics under `CONFIG_BTRFS_ASSERT`.
- Data model: `bio_paddrs[]` maps caller-owned bio pages, `stripe_pages[]`/`stripe_paddrs[]` map internally allocated pages, `stripe_uptodate_bitmap` tracks valid sectors, `error_bitmap` tracks failed sectors, and `dbitmap` tracks which vertical sectors actually contain user data to rewrite/scrub.
- Main flows: `raid56_parity_write()` builds an `rbio`, optionally plugs partial writes, then `rmw_rbio()` allocates parity/data pages, reads missing sectors if needed, verifies/rebuilds as needed, regenerates P/Q with `generate_pq_vertical*()`, and submits writes. `raid56_parity_recover()` marks failed sectors and drives `recover_rbio()`. Scrub uses `raid56_parity_alloc_scrub_rbio()`, `scrub_rbio()`, and `finish_parity_scrub()`.
- Dependencies: Linux block layer (`bio`, `submit_bio`, plugging), page APIs, RAID helpers (`xor_gen`, `raid6_call.gen_syndrome`, `raid6_*_recov`), Btrfs mapping/chunk metadata (`btrfs_io_context`, `btrfs_nr_parity_stripes()`), checksum lookup/verification, and Btrfs worker queues.
- Integration role: this is the bridge between logical Btrfs RAID56 IO and per-device bios. It also coordinates with device-replace logic through `replace_nr_stripes`/`replace_stripe_src`, and with scrub by allowing pre-cached data folios.
- Risks: locking is intricate (`cache_lock`, per-bucket hash lock, `bio_list_lock`, workqueue handoff, plug list ownership), so ordering bugs or stale cached pages would be serious. Recovery correctness depends on careful bitmap bookkeeping and csums. Scrub/rebuild paths must handle missing devices and RAID6 retry mirrors precisely.
- Visible study note: `recover_scrub_rbio()` uses `is_parity_stripe(faila/failb)`, but the macro in the header compares against sentinel values `RAID5_P_STRIPE`/`RAID6_Q_STRIPE` rather than in-rbio parity indexes like `nr_data` and `nr_data + 1`; that looks like a notable semantic mismatch worth checking in the wider tree.
