# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_fdma.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_fdma.c`
Purpose: generic Sparx5 FDMA implementation using physically contiguous descriptor/data memory and skb-backed RX/TX buffers. Important symbols: RX/TX activate/deactivate helpers program LLPs, channel config, and interrupts; `sparx5_fdma_rx_get_frame()` parses IFH and hands packets to the stack; `sparx5_fdma_napi_callback()` advances/reloads DCBs; `sparx5_fdma_injection_mode()` configures CPU ports and queue-system behavior for FDMA operation. Dependencies/integration: shared by the Sparx5 core through `ops->fdma_*`, relies on shared `fdma_*` helpers, IFH/PTP helpers, and numerous FDMA/QS/ASM/DSM/QFWD/HSCH registers. Risks/study notes: RX path uses `virt_to_phys()` on skb data and assumes allocator properties suitable for DMA; TX path writes directly into FDMA-owned contiguous memory rather than mapping skb memory; stop path polls `FDMA_PORT_CTRL_XTR_BUF_IS_EMPTY_GET(val) == 0`, which deserves hardware-semantics review because the condition name reads counterintuitively.
