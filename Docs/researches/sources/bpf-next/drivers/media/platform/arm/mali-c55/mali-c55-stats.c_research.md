# Research: sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-stats.c

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-stats.c`
Implements the metadata capture node that returns 3A statistics to userspace by copying histogram and metering regions from hardware into queued buffers. Important symbols are `metering_space_addrs`, `mali_c55_stats_cpu_read()`, `mali_c55_stats_fill_buffer()`, and the vb2 queue/start/stop operations. It depends on the frame-start IRQ flow in `core.c`, the ISP frame sequence counter, runtime PM, and the V4L2 metadata ABI type `V4L2_META_FMT_MALI_C55_STATS`. Risks/study notes: `segments_remaining`/`failed` are initialized but not used in the visible code, suggesting an earlier segmented-read design or future expansion; buffer fill happens opportunistically at frame start, so dropped stats buffers are expected if userspace under-queues.
