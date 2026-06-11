# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_rx.c

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_rx.c`
Purpose: RX-path hardware filter control, queue allocation/teardown, packet polling, and NAPI receive loop. Important symbols: `mlxbf_gige_rx_init()/deinit()`, `mlxbf_gige_rx_packet()`, `mlxbf_gige_poll()`, promisc/multicast/MAC-filter helpers. Dependencies/integration: uses coherent DMA rings plus per-buffer streaming mappings, relies on `valid_polarity` and CQE valid bit toggling, and re-enables RX interrupt readiness in NAPI completion. Risks/study notes: producer/consumer handling is unconventional because hardware exposes `RX_WQE_PI` and `RX_CQE_PACKET_CI`; polarity flips on wrap are easy to reason about incorrectly, and allocation failure during replenish drops progress for that CQE.
