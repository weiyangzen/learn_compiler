# Research: sources/bpf-next/drivers/md/raid5-cache.c

Source group: `group-002096-5a168fcfb524`
Grouped report: `Docs/researches/groups/group-002096-5a168fcfb524_research.md`

## `sources/bpf-next/drivers/md/raid5-cache.c`
- Purpose: RAID5/6 journal and cache implementation for md, covering write-through journaling and write-back caching, log-space reclamation, flush/FUA handling, degraded-mode fallback, and crash recovery.
- Core model: `struct r5l_log` owns the journal device, ring positions (`last_checkpoint`, `log_start`, `next_checkpoint`, `seq`), in-flight IO-unit lists, reclaim thread/work, journal mode, cached-stripe tracking, and the radix tree used to block chunk-aligned reads when write-back has dirty stripes.
- Journal unit: `struct r5l_io_unit` represents one metadata block plus following payload pages on the log device. State progresses via `IO_UNIT_RUNNING` -> `IO_UNIT_IO_START` -> `IO_UNIT_IO_END` -> `IO_UNIT_STRIPE_END`.
- Write path: `r5l_write_stripe()` logs parity/data for write-through or write-out phase; `r5c_try_caching_write()` and `r5c_cache_data()` implement write-back caching phase; `r5l_submit_current_io()`/`r5l_do_submit_io()` submit ordered journal writes; `r5l_log_endio()` and `r5l_log_flush_endio()` advance stripes back into the RAID5 state machine.
- Cache/reclaim behavior: `r5c_check_stripe_cache_usage()`, `r5c_check_cached_full_stripe()`, `r5c_flush_cache()`, `r5c_do_reclaim()`, and `r5l_do_reclaim()` decide when to flush cached stripes or reclaim ring space. Log pressure is tracked with `R5C_LOG_TIGHT` and `R5C_LOG_CRITICAL` via `r5c_update_log_state()`.
- Recovery path: `r5l_load_log()` validates the journal head from superblock state, then `r5l_recovery_log()` scans meta blocks, verifies CRCs, replays data+parity stripes directly, rewrites data-only stripes safely back into the journal, and finally transitions those cached stripes through normal write-out.
- Configuration/external API: exposes sysfs `journal_mode` (`r5c_journal_mode_show/store`) and exported `r5c_journal_mode_set()`. `r5l_init_log()`, `r5l_start()`, and `r5l_exit_log()` manage lifecycle; `r5c_update_on_rdev_error()` disables write-back asynchronously when the array becomes degraded or the journal device fails.
- Dependencies/integration: tightly coupled to `raid5.h` types like `struct stripe_head`, `struct r5conf`, and RAID5 state bits. Also depends on md thread infrastructure, block layer bios, `crc32c`, radix tree APIs, and md superblock update flows.
- Risks/study notes: correctness depends on ordering between journal persistence, cache flushes, and RAID-disk write-out; there are several deliberate `BUG_ON`/`WARN_ON` assertions. The code assumes `PAGE_SIZE == 4096`, uses pointer-encoded counters in a radix tree, and contains deadlock-sensitive reclaim/superblock interactions. Best study path is: `r5c_try_caching_write()` -> `r5c_cache_data()`/`r5l_write_stripe()` -> `r5l_log_endio()` -> reclaim/recovery logic.
