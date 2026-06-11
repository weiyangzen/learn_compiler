# Research: sources/bpf-next/drivers/md/dm-zoned-target.c

Source group: `group-002092-d3e262c5b63d`
Grouped report: `Docs/researches/groups/group-002092-d3e262c5b63d_research.md`

## `sources/bpf-next/drivers/md/dm-zoned-target.c`
- Purpose: the `dm-zoned` target implementation. It exposes zoned storage as a block device with chunk-based mapping, metadata-backed validity tracking, buffered handling for unaligned writes to sequential zones, periodic metadata flush, and background reclaim.
- Important symbols/configuration:
  - Core structs:
    - `struct dmz_bioctx` tracks original bio, active zone, device, and completion refs across cloned bios.
    - `struct dm_chunk_work` serializes bios per chunk through a radix-tree keyed work item.
    - `struct dmz_target` owns device descriptors, metadata, chunk workqueue, clone bioset, and flush machinery.
  - I/O path:
    - `dmz_submit_bio()` clones the bio to the selected zone/device at translated sector offsets, updates `zone->wp_block` for sequential writes, and chains completion.
    - `dmz_handle_read()` checks validity in data zone then buffer zone, submitting reads or zero-filling holes.
    - `dmz_handle_write()` chooses direct write vs buffered write depending on zone type and sequential write-pointer alignment.
    - `dmz_handle_discard()` invalidates relevant blocks in data and buffer zones.
    - `dmz_handle_bio()` acquires metadata read protection, gets chunk mapping, updates reclaim access time, dispatches by op, then releases mapping.
  - Concurrency:
    - `dmz_queue_chunk_work()` ensures bios for the same chunk serialize through one `dm_chunk_work`.
    - `dmz_chunk_work()` drains the per-chunk bio list under `chunk_lock`.
  - Flush:
    - `dmz_flush_work()` periodically flushes metadata and completes queued zero-length write bios used as flush requests.
  - Device lifecycle:
    - `dmz_get_zoned_device()`, `dmz_fixup_devices()`, `dmz_ctr()`, `dmz_dtr()`.
    - Multi-device mode requires device 0 regular and remaining devices zoned with equal zone sizes.
  - DM hooks:
    - `dmz_map()` handles alignment checks, flush handling, zone-boundary partial acceptance, and queueing to chunk work.
    - `dmz_io_hints()` exports 4 KiB block sizing and clears `BLK_FEAT_ZONED`, so the target presents drive-managed behavior.
    - `dmz_prepare_ioctl()`, `dmz_suspend()`, `dmz_resume()`, `dmz_iterate_devices()`, `dmz_status()`, `dmz_message()`.
    - `zoned_target` registers the target with `DM_TARGET_SINGLETON | DM_TARGET_MIXED_ZONED_MODEL`.
- Dependencies/configuration:
  - Built on `dm-zoned.h` plus workqueues, biosets, radix tree, DM target APIs, reclaim, and metadata modules.
  - Uses `DMZ_MIN_BIOS` as bioset pool sizing.
- Integration role:
  - It is the user-visible target binding all metadata/reclaim code into DM’s target model.
  - It also supplies `iterate_devices`, which matters for queue-limit and zoned capability computation in generic DM code.
- Risks:
  - Completion/refcount flow is dense: `dmz_bio_endio()`, `dmz_clone_endio()`, per-zone activation, and chunk-work refs must stay balanced.
  - The code increments zone activity in more than one place (`dmz_get_chunk_mapping()` and `dmz_handle_bio()`); that is worth tracing carefully when studying lifetimes.
  - Presenting the target as non-zoned (`limits->features &= ~BLK_FEAT_ZONED`) means correctness depends entirely on internal buffering/metadata.
- Study notes:
  - Read constructor path first to understand supported topologies and advertised capacity.
  - Then trace one read, one aligned sequential write, and one unaligned sequential write through mapping, bitmap updates, and endio.
