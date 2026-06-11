# Research: sources/bpf-next/drivers/md/dm-stripe.c

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-stripe.c`
- Purpose: striped DM target that maps logical sectors across multiple devices with fixed chunk size, plus limited error/event reporting and DAX support.
- Important symbols: `struct stripe_c` holds stripe count, stripe width, chunk size, per-stripe device/start offset array, and a work item for table events. `stripe_map_sector()` is the core logical-to-physical mapping routine.
- Constructor/config: `stripe_ctr()` validates `<stripes> <chunk_size> [<dev> <offset>]...`, requires target length divisibility by stripe count and chunk size, sets `ti->num_flush_bios`, discard/secure-erase/write-zeroes fanout counts, and `flush_bypasses_map = true`.
- Mapping behavior: normal bios map to one stripe; flushes use `dm_bio_get_target_bio_nr`; discard/secure erase/write zeroes use `stripe_map_range()` to carve per-stripe subranges. DAX helpers reuse mapping logic to redirect page offsets.
- Integration role: target `"striped"` advertises integrity/nowait/atomic-write/crypto pass-through features and emits INFO/TABLE/IMA status strings.
- Risks: arithmetic is branchy because both stripe count and chunk size may be non-powers-of-two; error eventing keys off device name string comparison in `stripe_end_io()` and only throttles by `DM_IO_ERROR_THRESHOLD`.
- Study notes: queue hints are meaningful here: `chunk_sectors`, `io_min`, `io_opt`, and discard limits are recomputed from chunk size and stripe count.
