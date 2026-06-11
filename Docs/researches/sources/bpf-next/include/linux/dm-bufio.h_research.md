# Research: sources/bpf-next/include/linux/dm-bufio.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dm-bufio.h`
Purpose: buffered block I/O cache API for device-mapper users. It exposes client creation, cached block read/write/new accessors, dirty tracking, flushing, discard/flush operations, and metadata accessors.

Important symbols: `struct dm_bufio_client`, `struct dm_buffer`, `DM_BUFIO_CLIENT_NO_SLEEP`, `dm_bufio_client_create()/destroy()`, `dm_bufio_read()/get()/new()`, `dm_bufio_release()`, dirty/flush functions, forget helpers, and query helpers like `dm_bufio_get_block_data()`. Dependencies include block devices, sectors, and the lower-level `dm_io_client` type.

Integration role: DM targets can cache fixed-size on-disk blocks with auxiliary per-buffer storage and writeback callbacks. Risks are explicit in the warning comment: there are strict buffer-holding limits to avoid deadlocks, and dirty data may be written before the explicit flush call due to memory pressure.

Study notes: ownership is important: callers hold a `struct dm_buffer *` token and must release it before the returned data pointer becomes invalid.
