# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_tx.c

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_tx.c`
Purpose: TX ring allocation/teardown, ring-availability accounting, completion draining, and packet transmit. Important symbols: `mlxbf_gige_tx_init()/deinit()`, `mlxbf_gige_start_xmit()`, `mlxbf_gige_handle_tx_complete()`, `mlxbf_gige_tx_buffs_avail()`, `mlxbf_gige_update_tx_wqe_next()`. Dependencies/integration: uses coherent TX WQE ring plus streaming DMA mappings for packet buffers, relies on NAPI polling for TX completion because there is no dedicated TX-complete IRQ. Risks/study notes: ring-full logic intentionally leaves one slot empty to disambiguate full vs empty; DMA-page-boundary workaround may copy packets into aligned SKBs, and completion ordering depends on `prev_tx_ci` / `tx_pi` lock discipline.
