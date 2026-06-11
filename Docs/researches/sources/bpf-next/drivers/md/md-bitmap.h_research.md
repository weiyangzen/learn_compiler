# Research: sources/bpf-next/drivers/md/md-bitmap.h

Source group: `group-002093-c94e980112c2`
Grouped report: `Docs/researches/groups/group-002093-c94e980112c2_research.md`

## `sources/bpf-next/drivers/md/md-bitmap.h`
- Purpose: shared bitmap interface and on-disk format definitions for MD bitmap implementations.
- Important symbols:
  - `BITMAP_MAGIC` and version constants `BITMAP_MAJOR_*`; version `6` is reserved for lockless bitmap (`md-llbitmap.c`).
  - `enum bitmap_state`: flag bits stored both in runtime `flags` and bitmap superblock `state`.
  - `bitmap_super_t`: fixed 256-byte on-disk header with UUID, events, `events_cleared`, `sync_size`, `chunksize`, `daemon_sleep`, cluster fields.
  - `struct md_bitmap_stats`: minimal stats returned by implementations.
  - `struct bitmap_operations`: the callback surface for classic bitmap, llbitmap, and the “none” stub.
- Dependencies:
  - MD core types from `md.h`; `struct file` and sysfs `attribute_group` appear in the API.
- Integration role:
  - Defines the ABI between MD core and bitmap implementations.
  - Inline helpers `md_bitmap_registered()`, `md_bitmap_enabled()`, `md_bitmap_start_sync()`, `md_bitmap_end_sync()` give callers a uniform fallback when no bitmap exists.
- Risks:
  - `bitmap_super_t` is persistent format; field meaning and endian/version handling must stay compatible.
  - The callback table is broad and partly optional, so callers must know which operations are meaningful for a given implementation.
- Study notes:
  - The comments on `events`, `events_cleared`, and `sync_size` are the best guide to replay/recovery semantics.
  - This header is the contract to compare when reading `md-bitmap.c` versus `md-llbitmap.c`.
