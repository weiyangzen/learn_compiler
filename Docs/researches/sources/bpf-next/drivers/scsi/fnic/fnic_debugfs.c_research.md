# Research: sources/bpf-next/drivers/scsi/fnic/fnic_debugfs.c

Source group: `group-003203-8801868c67e1`
Grouped report: `Docs/researches/groups/group-003203-8801868c67e1_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_debugfs.c`
Purpose: builds the FNIC `debugfs` surface for trace control, FC trace dumps, per-host stats dumps, and stats reset. It is the user-visible diagnostics/control shim over internal trace/stats state.

- Important symbols: `fnic_debugfs_init/terminate()` create the root `fnic/` and `statistics/` dirs and allocate `fc_trc_flag`; `fnic_trace_ctrl_{read,write}()` multiplex three control files (`tracing_enable`, `fc_trace_enable`, `fc_trace_clear`) via `file->private_data`; `fnic_trace_debugfs_open()` snapshots either FNIC trace or FC trace into a temporary buffer; `fnic_stats_debugfs_init()` creates `statistics/hostN/{stats,reset_stats}`.
- Configuration/data model: `fc_trc_flag` stores small numeric tags used as `i_private` selectors. Stats reset clears most counters but intentionally preserves the first `u64` field of `io_stats`/`fw_stats` via `memset(io_stats_p+1, ...)`, implying the leading fields are treated specially.
- Dependencies: Linux `debugfs`, `vmalloc`, `simple_read_from_buffer`, and many FNIC globals/helpers defined elsewhere (`fnic_tracing_enabled`, `fnic_fc_tracing_enabled`, `fnic_fc_trace_cleared`, `fnic_get_trace_data`, `fnic_fc_trace_get_data`, `fnic_get_stats_data`, `fnic_get_debug_info`).
- Integration role: per-adapter stats files bind `inode->i_private` to `struct fnic *`, so this file is the bridge between runtime adapter instances and userspace observability/reset hooks.
- Risks: no obvious synchronization around trace-enable globals or stats zeroing; `debugfs_create_*` return values are not checked; `fc_trc_flag` is heap-allocated only to hold constant tag values; pointer-tagging through `&(fc_trc_flag->field)` relies on `fc_trc_flag` lifetime matching all debugfs files.
- Study notes: follow `struct fnic_stats` layout when reading the partial-reset logic, and inspect trace producers/consumers (`fnic_trace_*`, `fnic_fc_trace_*`) to understand the buffer sizing `array3_size(3, pages, PAGE_SIZE)`.
