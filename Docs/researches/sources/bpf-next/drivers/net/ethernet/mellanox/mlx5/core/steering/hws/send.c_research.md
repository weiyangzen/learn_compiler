# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/send.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/send.c`
- Purpose: owns the HWS send path for steering rule programming: builds GTA WQEs, posts them to the SQ, polls CQ completions, retries collision cases, and maintains per-rule completion/status bookkeeping.
- Important symbols: `mlx5hws_send_add_new_dep_wqe()` / `mlx5hws_send_all_dep_wqe()` manage deferred dependent WQEs; `mlx5hws_send_engine_post_*()` is the generic WQE assembly API; `mlx5hws_send_ste()` splits one logical STE update across `rtc_0`/`rtc_1`; `hws_send_engine_update_rule()` advances rule status and cleanup; `mlx5hws_send_stes_fw()` is the firmware-command fallback path.
- Dependencies: heavy use of mlx5 SQ/CQ helpers (`mlx5_wq_cyc_*`, `mlx5_cqwq_*`, `mlx5_write64`), HW memory ordering (`dma_wmb`, `wmb`), CQE decoding, and rule/matcher/table state from `internal.h`.
- Integration role: this is the async execution engine underneath HWS rule create/update/delete/move operations; callers fill `mlx5hws_send_ste_attr`, then completion paths feed `mlx5hws_flow_op_result`.
- Risks: ring math depends on power-of-two sizing and correct `buf_mask`; error handling is stateful and subtle around `retry_id`, resize/move cleanup, and `pending_wqes`; FW fallback cannot do hardware fencing and compensates by draining the queue first; completion routing differs when `res_nb` is exhausted (`gen_comp` side queue).
- Study notes: trace `wr_priv[idx]` from post to CQ poll, especially `id/retry_id/used_id/rule/user_data/num_wqebbs`; the rule lifecycle is encoded by increment/decrement of `pending_wqes` plus status transitions on the last completion.
