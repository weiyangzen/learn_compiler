# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_eth_com.h

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_eth_com.h`
- Purpose: shared ENA Ethernet datapath interface between the higher-level netdev/XDP code and the lower-level `ena_com` queue logic.
- Important symbols: `ena_com_tx_ctx` and `ena_com_rx_ctx` carry per-packet metadata; `ENA_LLQ_HEADER`/`ENA_LLQ_LARGE_HEADER` derive inline-header capacity after reserving descriptor space; exported helpers `ena_com_prepare_tx`, `ena_com_rx_pkt`, `ena_com_add_single_rx_desc`.
- Dependencies: pulls queue/device types from `ena_com.h` and protocol/descriptor register definitions from ENA I/O headers; uses kernel MMIO helpers (`writel`), barriers (`dma_rmb`), and debug/error logging.
- Integration role: inline helpers here are on hot paths for queue-space accounting, LLQ doorbell decisions, completion consumption, interrupt unmasking, and NUMA hint programming; `ena_netdev.c` and `ena_xdp.c` rely on these semantics directly.
- Risks: queue math assumes power-of-two depths and intentionally approximate LLQ space accounting; metadata caching correctness depends on `memcmp` over `struct ena_com_tx_meta`; completion parsing is phase-bit driven, so stale phase/head handling would corrupt req_id accounting.
- Study notes: `ena_com_is_doorbell_needed()` and `ena_com_tx_comp_req_id_get()` are the key control points for understanding burst-mode LLQ transmission and completion ownership.
