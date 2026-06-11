# Research: sources/bpf-next/drivers/md/bcache/bcache.h

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/md/bcache/bcache.h`
- Main internal bcache header. It contains a long architecture overview plus the in-memory definitions for buckets, cache devices, cached devices, cache sets, allocator reserves, flags, and many inline helpers used across the subsystem.
- Key symbols: `struct bucket`, `struct bcache_device`, `struct cached_dev`, `struct cache`, `struct cache_set`; GC/priority bitfield macros (`GC_MARK`, `GC_SECTORS_USED`, `GC_MOVE`); state flags like `CACHE_SET_*`; pointer/bucket helpers such as `PTR_BUCKET()`, `bucket_gc_gen()`, and `closure_bio_submit()`.
- Risks/study notes: this file encodes many locking and lifetime contracts implicitly in comments and inline helpers rather than types; the subsystem relies on bitfield-like packing inside `struct bucket` plus atomic access conventions; the top-of-file commentary is high-value reading because later source assumes that mental model.
