# Research: sources/bpf-next/drivers/md/dm-vdo/dedupe.h

Source group: `group-002085-c31cc75318e0`
Grouped report: `Docs/researches/groups/group-002085-c31cc75318e0_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/dedupe.h`
- Purpose: public interface and shared structs for dedupe/hash-zone machinery.
- Main exported types: `struct dedupe_context` wraps a UDS request plus zone-local bookkeeping for pending/timed-out completion handling; `struct hash_zone` defines per-zone lock maps, pooled `hash_lock`s, statistics, timeout timer/completion, and a fixed array of dedupe contexts sized by `MAXIMUM_VDO_USER_VIOS`.
- Main APIs: hash-lock acquisition/re-entry/release (`vdo_acquire_hash_lock`, `vdo_continue_hash_lock`, `vdo_release_hash_lock`), failure cleanup, compressed-write lock sharing, hash-zone construction/destruction/drain/resume, dedupe stats/state reporting, and dm message/index control helpers.
- Configuration surface: exposes mutable globals `vdo_dedupe_index_timeout_interval` and `vdo_dedupe_index_min_timer_interval` plus setters, so timeout behavior is runtime-configurable.
- Integration role: this header is the contract between the dedupe engine and the larger VDO stack (`vdo`, `data_vio`, admin lifecycle, stats, wait queues, UDS/indexer).
- Risks/study notes: `hash_lock` is intentionally opaque here, so callers can only interact through APIs. `hash_zone.active` is non-atomic in the struct but updated with `WRITE_ONCE` conventions in the implementation; readers should treat the implementation’s thread-affinity rules as part of the ABI.
