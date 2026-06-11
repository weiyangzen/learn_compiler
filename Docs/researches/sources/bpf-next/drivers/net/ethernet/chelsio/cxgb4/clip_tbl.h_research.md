# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/clip_tbl.h

Source group: `group-002432-dd1cae791caa`
Grouped report: `Docs/researches/groups/group-002432-dd1cae791caa_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/clip_tbl.h`
- Declares the CLIP table data model: `struct clip_entry` stores a refcounted IPv4/IPv6 sockaddr plus list linkage and a per-entry spinlock; `struct clip_tbl` owns the free list, hash buckets, counters, and lock.
- Important symbols are the flexible-array `hash_list[]`, `CLIPT_MIN_HASH_BUCKETS`, and the public API prototypes for init, get/release, root-device refresh, debugfs/seqfile display, and cleanup.
- Integration role: shared contract between the CLIP implementation and the wider driver via `adapter->clipt` in `cxgb4.h`. Study note: the table uses a global RW lock plus per-entry spinlock, so callers need to understand both layers when reviewing lifetime/concurrency.
