# Research: sources/bpf-next/fs/f2fs/iostat.c

Source group: `group-003580-e384b68b06ae`
Grouped report: `Docs/researches/groups/group-003580-e384b68b06ae_research.md`

## `sources/bpf-next/fs/f2fs/iostat.c`

Purpose: implements F2FS runtime I/O accounting and latency tracking, exposing counters through `seq_file`, periodic tracepoints, and per-bio latency context management.

Important symbols/configuration:
- `iostat_info_seq_show()` prints cumulative byte/count/average stats for `enum iostat_type`, read-folio order counts, and “other” ops.
- `f2fs_record_iostat()` emits periodic deltas through `trace_f2fs_iostat()` and calls `__record_iostat_latency()` for latency snapshots.
- `f2fs_update_iostat()` and `f2fs_update_read_folio_count()` are the hot-path accounting entry points guarded by `sbi->iostat_enable`.
- `iostat_alloc_and_bind_ctx()`, `iostat_update_submit_ctx()`, and `iostat_update_and_unbind_ctx()` manage `bio->bi_private` wrapping so submit/completion can measure latency.
- Global allocators `bio_iostat_ctx_cache` and `bio_iostat_ctx_pool` are initialized by `f2fs_init_iostat_processing()`.
- Compression-aware accounting is conditional on `CONFIG_F2FS_FS_COMPRESSION`; the whole facility depends on declarations in `iostat.h`.

Dependencies:
- `struct f2fs_sb_info` fields such as `iostat_bytes`, `iostat_count`, `iostat_io_lat`, locks, and period state.
- Kernel timing/helpers: `jiffies`, `ktime_get_real_seconds()`, `msecs_to_jiffies()`, `jiffies_to_msecs()`.
- Tracepoints from `<trace/events/f2fs.h>`.
- BIO completion path semantics via `bio->bi_private`.

Integration role:
- Central aggregation layer for filesystem-visible and tracepoint-visible I/O metrics.
- Bridges node/data/meta I/O submission paths with completion-time latency accounting.
- Supports proc/debugfs-style reporting via `seq_file` and external observability via tracepoints.

Risks:
- `bio->bi_private` is repurposed; callers must preserve the bind/unbind protocol exactly or post-read / `sbi` pointers will be restored incorrectly.
- Periodic tracing uses lockless time checks plus locked recheck; correct but easy to misuse if copied elsewhere.
- Latency stats are reset after each trace emission, so consumers must understand they are period snapshots, not cumulative totals.
- `MAX_IOSTAT_PERIOD_MS` comment says “1 day” but value `8640000` is 2.4 hours; either comment or constant is inconsistent in visible code.

Study notes:
- Read alongside the sites that call `iostat_alloc_and_bind_ctx()` and `iostat_update_submit_ctx()` to understand BIO lifecycle coverage.
- Map `enum iostat_type` values from core F2FS headers to the printed categories here.
- Tracepoints are the main external ABI-like interface for tooling; field stability matters more than the `seq_file` formatting.
