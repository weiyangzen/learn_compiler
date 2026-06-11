# Research: sources/bpf-next/drivers/md/raid5-ppl.c

Source group: `group-002097-a5c9cdcbb323`
Grouped report: `Docs/researches/groups/group-002097-a5c9cdcbb323_research.md`

## `sources/bpf-next/drivers/md/raid5-ppl.c`

Implements the RAID5 Partial Parity Log (PPL), a distributed on-disk log used to close the RAID5 write hole. Each member disk gets a `struct ppl_log`; writes are logged on the stripe’s parity disk as a 4 KB `ppl_header` plus partial-parity pages. Normal runtime flow is: `ppl_write_stripe()` decides whether a stripe should be trapped into PPL, `ppl_log_stripe()` appends/merges it into the current `ppl_io_unit`, `ppl_write_stripe_run()` submits the oldest not-yet-submitted unit, `ppl_log_endio()` releases trapped stripes once the PPL write lands, and `ppl_stripe_write_finished()` retires the unit after array data/parity writes (and optional device cache flushes) complete. Recovery flow is: `ppl_load()` / `ppl_load_distributed()` scan member PPL areas, validate header CRC/signature/generation, and `ppl_recover()` + `ppl_recover_entry()` reconstruct parity by XORing modified data and logged partial parity.

Important symbols and configuration:
- `struct ppl_conf`: shared array-wide state, including per-disk `child_logs`, sequence counter `seq`, allocation pools/biosets, recovery counters, and deferred `no_mem_stripes`.
- `struct ppl_log`: per-member-disk log state, including `current_io`, ordered `io_list`, PPL region cursor `next_io_sector`, `entry_space`, `use_multippl`, write-cache tracking, and flush bitmap.
- `struct ppl_io_unit`: one PPL write batch; owns header page, linked stripes, sequence, pending stripe/flush counters, and inline bio storage.
- `PPL_SPACE_SIZE` is 128 KB of payload space per logical PPL region; `ppl_init_child_log()` enables multi-PPL rotation if the reserved space is at least two header+payload regions.
- `ppl_init_log()` enforces hard compatibility gates: only RAID5, `PAGE_SIZE == 4096`, no bitmap, no journal, and disk count limited by `disk_flush_bitmap` width.
- `ppl_validate_rdev()` verifies reserved PPL space is large enough, stripe-aligned, and non-overlapping with data/superblock areas.

Dependencies and integration role:
- Deeply tied to md/raid5 internals via `struct stripe_head`, `struct r5conf`, `raid5_compute_sector()`, `raid5_release_stripe()`, stripe state bits, and md error/state management.
- Uses async XOR/memcpy (`async_xor`, `async_memcpy`, `async_tx_quiesce`) both for runtime partial-parity generation (`ops_run_partial_parity()`) and recovery helper `ppl_xor()`.
- Uses block layer primitives heavily: inline/chained bios for log writes, `REQ_FUA` / `REQ_PREFLUSH`, `blkdev_issue_flush()`, `blkdev_issue_zeroout()`, `sync_page_io()`, `bioset_init()`, `mempool_init()`.
- Recovery behavior depends on metadata mode: internal metadata derives `signature` from array UUID; external metadata accepts per-drive signatures during scan, then cross-checks consistency across drives in `ppl_load()`.

Risks and sharp edges visible here:
- Allocation failure during logging is not fatal; stripes are queued on `no_mem_stripes` and retried later. This avoids immediate failure but adds deferred-state complexity.
- Submission ordering is strict: one `ppl_io_unit` per `ppl_log` may be in flight, and quiesce waits on that property. Throughput can bottleneck behind slow log or flush completion.
- CRC/signature mismatches during load increment `mismatch_count`; enabling PPL on an already-running array rejects any mismatch, while cold-start recovery is more tolerant.
- Recovery assumes all modified data disks are readable; missing or read-failed members suppress recovery for that entry or fail outright with `md_error()`.
- There are a few hard assertions (`BUG_ON`) around data-disk counting and parity-disk mapping, so inconsistent metadata/state can escalate to kernel crash rather than graceful error handling.
- `ppl_write_hint_store()` parses and validates input but does not actually persist `new` into `ppl_conf->write_hint`; the sysfs knob is effectively a stub in this file.

Study notes:
- The core optimization is entry coalescing in `ppl_log_stripe()`: consecutive stripes can share one header entry if they touch the same data-disk set and remain chunk-consistent.
- Full-stripe writes are logged as metadata only (`pp_size == 0`), because recovery can recompute parity from full data without saved partial parity.
- Multi-PPL mode rotates `next_io_sector` through a larger reserved area using generation numbers; single-PPL mode rewrites the fixed header region each time.
- Cache flushes are deferred until all trapped stripe writes finish, and only for member disks that both have writeback cache enabled and participated in the write set.
