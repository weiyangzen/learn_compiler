# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/tx_common.c

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/tx_common.c`
Provides shared Siena TX queue lifecycle, descriptor accounting, DMA mapping, completion handling, and TSO fallback support. Key functions are `efx_siena_probe_tx_queue()`, `efx_siena_init_tx_queue()`, `efx_siena_tx_map_data()`, `efx_siena_xmit_done()`, `efx_siena_enqueue_unwind()`, and `efx_siena_tx_tso_fallback()`. It depends on NIC-specific probe/init/remove hooks, DMA APIs, SKB/XDP completion logic, and PTP timestamp extraction on TX completion. Risks are in the descriptor/accounting invariants: partial DMA-map failures rely on unwind by the caller, spurious completions trigger a scheduled reset, and the buffer flags (`EFX_TX_BUF_*`) drive both DMA unmap behavior and completion ownership.
