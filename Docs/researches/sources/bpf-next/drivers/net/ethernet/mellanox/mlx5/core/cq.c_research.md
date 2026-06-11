# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/cq.c

Source group: `group-002553-d8f0150e1c13`
Grouped report: `Docs/researches/groups/group-002553-d8f0150e1c13_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/cq.c`
- Purpose: core CQ object management plus deferred completion processing via EQ tasklets.
- Important symbols/configuration: `mlx5_cq_tasklet_cb()` drains a per-EQ CQ list for up to `TASKLET_MAX_TIME`; `mlx5_add_cq_to_tasklet()` queues a CQ once and takes a ref so the tasklet can safely invoke `mcq->tasklet_ctx.comp()`. `mlx5_create_cq()` issues `CREATE_CQ`, initializes software state (`cqn`, consumer index, arm sequence, EQ binding, refcount/completion), attaches the CQ to both completion and async EQ trees, and registers debugfs state. `mlx5_core_destroy_cq()` removes from EQ trees, issues `DESTROY_CQ`, synchronizes IRQs, and waits for the last ref.
- Dependencies: uses the mlx5 command layer, EQ mapping/helpers (`mlx5_eqn2comp_eq`, `mlx5_eq_add_cq`, `mlx5_get_async_eq`), refcount/completion primitives, and CQ-related mailbox macros.
- Integration role: bridges firmware CQ objects with host interrupt/tasklet processing; it is the point where created CQs become visible to EQ dispatch and async event delivery.
- Risks: correctness depends on CQ refcounting across IRQ/tasklet/destroy races. The tasklet processing loop is intentionally time-bounded and may reschedule itself, so latency can stretch under heavy load. Destroy ordering matters: remove from EQ trees before destroy command, then `synchronize_irq()`, then drop the final reference.
- Study notes: distinguish three aspects of a CQ here: firmware object creation, EQ registration for event routing, and deferred completion execution in the tasklet path.
