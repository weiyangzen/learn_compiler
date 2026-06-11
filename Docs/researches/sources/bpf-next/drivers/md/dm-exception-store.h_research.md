# Research: sources/bpf-next/drivers/md/dm-exception-store.h

Source group: `group-002078-d6086241b91a`
Grouped report: `Docs/researches/groups/group-002078-d6086241b91a_research.md`

## `sources/bpf-next/drivers/md/dm-exception-store.h`
Purpose: public interface and core data structures for DM snapshot exception stores. Important symbols/config: `chunk_t`, `struct dm_exception` (with compact contiguous-run encoding in `new_chunk` high bits), `struct dm_exception_store_type` vtable, and `struct dm_exception_store` instance state; inline helpers `dm_chunk_number()`, `dm_consecutive_chunk_count_*()`, and `sector_to_chunk()` define the chunk-number ABI. Dependencies: block layer types, device-mapper core, snapshot internals via forward declarations and `dm_snap_origin()`/`dm_snap_cow()`. Integration role: this header is the contract between snapshot core and store implementations: metadata load, exception allocation/commit, merge handling, invalidation, status, and usage reporting all come through this vtable. Risks: the contiguous-chunk encoding assumes 56 bits for chunk number and 8 bits for run length, so consumers must preserve that bit layout; chunk size must remain power-of-two and compatible with both devices. Study notes: read this before store implementations; it explains what “prepare/commit exception” and “prepare/commit merge” are expected to guarantee.
