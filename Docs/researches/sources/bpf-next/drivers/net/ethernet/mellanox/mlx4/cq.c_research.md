# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/cq.c

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/cq.c`
- Purpose: generic completion queue management for mlx4, including HW allocation, command programming, interrupt/tasklet completion dispatch, resize/moderation, and teardown.
- Important symbols/configuration: `mlx4_cq_tasklet_cb()`, `mlx4_cq_completion()`, `mlx4_cq_event()`, `mlx4_cq_alloc/free()`, `mlx4_cq_modify()`, `mlx4_cq_resize()`, and CQ table init/cleanup.
- Dependencies/integration: relies on `mlx4_cmd*` APIs, ICM/table/bitmap allocators, EQ metadata, and exported queue-resource helpers from `alloc.c`; Ethernet code in `en_cq.c` wraps these APIs.
- Risks/study notes: CQ free waits on refcounted tasklet users after `synchronize_irq()`, so ordering is critical; tasklet processing is time-sliced to 2 ms and reschedules leftovers; user/kernel CQ initialization to `0xcc` is firmware-visible behavior, not just a debug fill.
