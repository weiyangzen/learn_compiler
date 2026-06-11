# Research: sources/bpf-next/include/trace/events/bcache.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/trace/events/bcache.h`
- Purpose: tracepoints for bcache request flow, journaling, btree operations, GC, allocation, invalidation, and writeback.
- Important symbols/configuration: reusable event classes for requests, bios, keys (`struct bkey`), btree nodes, and cache sets support a broad set of concrete events such as `bcache_request_start/end`, `bcache_read`, `bcache_write`, journal events, btree read/write/split/root updates, allocator events, and writeback collisions. Printed fields prominently use `KEY_*` macros and bucket computations like `PTR_BUCKET_NR`.
- Dependencies/integration: depends on `linux/tracepoint.h` and bcache-internal structs/macros (`struct bcache_device`, `struct cache_set`, `struct btree`, `struct cache`, `KEY_INODE`, `GC_SECTORS_USED`, etc.), so it is tightly coupled to implementation internals.
- Risks/study notes: some field naming is potentially misleading, e.g. `orig_sector` in `bcache_request` is declared as `dev_t` but assigned a sector expression. Many traces assume internal macro semantics and struct layout stability; they are useful for studying cache lifecycle and GC behavior.
