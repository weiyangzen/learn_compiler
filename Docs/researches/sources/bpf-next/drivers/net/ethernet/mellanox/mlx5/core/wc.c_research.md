# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/wc.c

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/wc.c`
Purpose: runtime write-combining support probe using a synthetic SQ/CQ pair and BlueFlame doorbells. Important symbols: `mlx5_wc_support_get()`, `mlx5_core_test_wc()`, `mlx5_wc_post_nop()`, `mlx5_wc_poll_cq()`, `TEST_WC_*` sizing constants, optional ARM64 NEON fast path in `mlx5_iowrite64_copy()`. Dependencies/integration: builds on `wq.[ch]`, CQ/SQ core create/modify/destroy ops, bfreg allocation, CQ polling, and per-device `wc_state` / `wc_state_lock`; SF devices inherit parent WC result. Risks/study notes: correctness depends on CQE ownership rules and memory barriers around WQE visibility / doorbells / CQ consumption; unsupported state is inferred from returned `wqe_counter`, so this is tightly coupled to device behavior.
