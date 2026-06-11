# Research: sources/bpf-next/drivers/md/dm-io.c

Source group: `group-002079-073ab4711043`
Grouped report: `Docs/researches/groups/group-002079-073ab4711043_research.md`

## `sources/bpf-next/drivers/md/dm-io.c`
- Purpose: generic device-mapper I/O submission helper that maps page lists, bios, vmalloc memory, or kernel memory into one or more bios and completes through sync or async callbacks.
- Important symbols/configuration:
  - Public client object: `struct dm_io_client` with mempool + bioset.
  - Per-request tracker: `struct io`, aligned so region index bits can be packed into `bio->bi_private`.
  - Memory-source abstraction: `struct dpages` with implementations for page lists, bios, vmalloc, and kmalloc memory.
  - Top-level API: `dm_io()`, plus client lifecycle `dm_io_client_create()` / `dm_io_client_destroy()`.
- Dependencies:
  - `bio`, `mempool`, `completion`, `device-mapper`, and DM core helpers.
- Integration role:
  - Common low-level building block used by DM targets/subsystems such as `dm-integrity` and `dm-kcopyd`.
  - Handles splitting requests into multiple bios, multi-region writes, sync wrappers over async submission, and vmap flush/invalidate handling.
- Risks:
  - Region packing into `bi_private` depends on `struct io` alignment matching `DM_IO_MAX_REGIONS`.
  - Multi-region reads are explicitly rejected; callers must understand the write-only fanout model.
  - Special commands (`DISCARD`, `WRITE_ZEROES`) bypass page population and depend on queue limits.
- Study notes:
  - Main call chain: `dm_io()` -> `dp_init()` -> `sync_io()`/`async_io()` -> `dispatch_io()` -> `do_region()` -> `endio()`.
  - `dpages` is the main design abstraction; understanding it explains how one API supports multiple memory backing types.
