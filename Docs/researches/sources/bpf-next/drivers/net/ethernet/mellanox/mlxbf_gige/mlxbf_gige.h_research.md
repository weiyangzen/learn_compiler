# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige.h

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige.h`
Purpose: central private header for the BlueField GigE driver: queue sizing limits, MMIO/DMA assumptions, stats, MDIO gateway description, link callbacks, and the `struct mlxbf_gige` device state. Important symbols: RX/TX ring limits, 2KB buffer / 4KB DMA-page constraints, filter/IRQ indices, `struct mlxbf_gige_stats`, `struct mlxbf_gige_mdio_gw`, function prototypes. Dependencies/integration: pulled by all driver C files; encodes software-visible TX/RX WQE/CQE layouts that must match hardware. Risks/study notes: fixed-size `rx_skb[]` / `tx_skb[]` arrays are bounded by compile-time maxima, so runtime queue size changes must stay within those limits.
