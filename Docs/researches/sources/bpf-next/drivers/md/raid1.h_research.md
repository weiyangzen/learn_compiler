# Research: sources/bpf-next/drivers/md/raid1.h

Source group: `group-002095-6c1f7d4a716a`
Grouped report: `Docs/researches/groups/group-002095-6c1f7d4a716a_research.md`

## `sources/bpf-next/drivers/md/raid1.h`
- Purpose: private RAID1 data structures, barrier-bucket sizing rules, and per-request state definitions used by `raid1.c`.
- Important symbols/configuration: `BARRIER_UNIT_SECTOR_BITS`/`BARRIER_UNIT_SECTOR_SIZE` define the unit over which normal I/O and sync I/O are coordinated; `BARRIER_BUCKETS_NR_BITS`/`BARRIER_BUCKETS_NR` size the per-page atomic arrays used for barrier bookkeeping; `struct raid1_info` tracks each member and simple read locality (`head_position`, sequential-read fields); `struct r1conf` is the full runtime state for RAID1, including mirror slots, pending/waiting/queued/barrier counters, mempools, split bioset, temp page, pending-write list, retry lists, and cluster resync window; `struct r1bio` is the per-I/O private object with flexible `bios[]`; `enum r1bio_state` encodes read/write/sync/behind/error progress; `sector_to_idx()` hashes sectors to barrier buckets.
- Dependencies: uses MD core types (`mddev`, `md_rdev`, `md_thread`), bio infrastructure, atomics, lists, wait queues, and page macros from kernel headers pulled by the `.c` file.
- Integration role: this header defines the in-memory ABI for RAID1 internals. `r1conf` is stored in `mddev->private`, `r1bio` instances move through request/completion/retry/resync code, and the barrier-bucket constants shape synchronization behavior throughout `raid1.c`.
- Risks: the comment on `raid1_info.rdev` is critical: it can become `NULL` asynchronously, so only the documented access patterns are safe; the page-sized atomic-array assumption for barrier buckets is structural and must stay in sync with type sizes; `struct r1bio` is a flexible-array allocation and explicitly forbids adding fields after `bios[]`.
- Study notes: this header is the map for reading `raid1.c`. The most important concepts to internalize first are the barrier bucket model, the doubled mirror array for replacements, and the `r1bio` state bits.
