# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_intr.c

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_intr.c`
Purpose: IRQ handlers and registration for error, RX, and LLU/PLU interrupts. Important symbols: `mlxbf_gige_error_intr()`, `mlxbf_gige_rx_intr()`, `mlxbf_gige_request_irqs()`, `mlxbf_gige_free_irqs()`. Dependencies/integration: updates software stats, acknowledges latched error bits in `INT_STATUS`, and hands RX work to NAPI. Risks/study notes: RX interrupt enable/disable is partly hardware-managed (`INT_MASK` bit auto-set), so the true rearm path lives in NAPI code, not the IRQ handler.
