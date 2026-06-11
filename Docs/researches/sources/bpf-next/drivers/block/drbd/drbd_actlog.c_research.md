# Research: sources/bpf-next/drivers/block/drbd/drbd_actlog.c

Source group: `group-001060-fb369c4716f1`
Grouped report: `Docs/researches/groups/group-001060-fb369c4716f1_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_actlog.c`
- Purpose: Implements DRBD activity log and resync-extent coordination, plus synchronous metadata page I/O for activity-log transactions.
- Important symbols/config: `struct al_transaction_on_disk` is the 4 KiB on-disk transaction format with big-endian fields and `crc32c`; `drbd_md_get_buffer()/put_buffer()` serialize metadata page use; `drbd_al_begin_io_*()` and `drbd_al_complete_io()` manage active-log extent admission; `drbd_rs_begin_io()/complete_io()` manage resync extent locking and throttling.
- Dependencies: internal DRBD types and LRU-cache helpers (`lc_*`), bitmap helpers from `drbd_bitmap.c`, metadata bio submission (`drbd_md_endio`, `drbd_md_io_bio_set`), state/flag helpers, wait queues and spinlocks.
- Integration role: sits between normal write I/O and metadata consistency. It ensures writes activate appropriate AL extents, persists transactions to on-disk metadata, coordinates with resync so application writes and resync do not race unsafely, and updates bitmap progress bookkeeping.
- Risks: correctness depends on tight lock ordering and refcount discipline across `al_lock`, LRU cache elements, wait queues, and `get_ldev`; several paths intentionally avoid blocking or degrade to retries (`-ENOBUFS`, `-EAGAIN`, priority bits); metadata timeouts can trigger force-detach; multi-extent requests and resync throttling logic are subtle.
- Study notes: start with `drbd_al_begin_io_prepare/commit`, then `__al_write_transaction()`, then the resync path (`drbd_rs_begin_io`, `drbd_try_rs_begin_io`, `update_sync_bits`). The key abstraction is that AL extents are smaller than resync extents, so the file constantly translates and arbitrates between the two.
