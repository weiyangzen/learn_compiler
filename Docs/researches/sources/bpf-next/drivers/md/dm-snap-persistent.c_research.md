# Research: sources/bpf-next/drivers/md/dm-snap-persistent.c

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-snap-persistent.c`
- Purpose: persistent snapshot exception store implementation backed by on-disk metadata on the COW device.
- Important symbols: on-disk ABI is `struct disk_header` (`magic`, `valid`, `version`, `chunk_size`) plus `struct disk_exception { old_chunk, new_chunk }`, all little-endian and `__packed`; in-memory state lives in `struct pstore`.
- Metadata layout: chunk 0 is the header; subsequent metadata areas are interleaved with data chunks. `area_location()` and `skip_metadata()` encode that geometry; `insert_exceptions()` uses `new_chunk == 0` as end-of-metadata sentinel.
- I/O path: `chunk_io()` issues chunk-aligned reads/writes via `dm_io`; metadata writes are bounced through `metadata_wq` to avoid `submit_bio_noacct` recursion. `read_header()` can override supplied chunk size from disk metadata and reinitialize buffers.
- Integration role: registers two exception-store types, `"persistent"` and legacy `"P"`, both wiring `ctr/dtr/read_metadata/prepare_exception/commit_exception/prepare_merge/commit_merge/drop_snapshot/usage/status`.
- Correctness/risk points: version is fixed at `SNAPSHOT_DISK_VERSION 1` with no compatibility layer; invalid header or bad chunk size aborts load; commit batching relies on `pending_count` and callback arrays; merge bookkeeping intentionally allows `next_free` to be approximate after merge begins.
- Study notes: this file is the concrete persistence backend that `dm-snap.c` calls through `store->type`; merge support is fully implemented here, unlike the transient store.
