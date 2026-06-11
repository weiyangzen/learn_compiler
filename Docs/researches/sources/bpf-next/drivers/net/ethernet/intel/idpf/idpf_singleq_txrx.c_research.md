# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_singleq_txrx.c

Source group: `group-002510-8e70944d26b0`
Grouped report: `Docs/researches/groups/group-002510-8e70944d26b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_singleq_txrx.c`
- Purpose: single-queue data path for TX and RX, including checksum/TSO preparation, descriptor building, DMA mapping/unmapping, NAPI polling, XDP handoff, and queue cleanup/refill.
- Important symbols: `idpf_tx_singleq_csum`, `idpf_tx_singleq_build_ctx_desc`, and `idpf_tx_singleq_map` construct base/context descriptors; `idpf_tx_singleq_clean` reclaims completed TX work; `idpf_rx_singleq_extract_*`, `idpf_rx_singleq_*_csum/hash`, and `idpf_rx_singleq_clean` decode descriptors, run XDP/libeth receive helpers, and refill page-pool buffers; `idpf_vport_singleq_napi_poll` coordinates RX/TX cleaning.
- Dependencies/integration: heavily depends on `libeth` (`page_pool`, XDP, queue stats helpers, packet-type decode), `virtchnl2_rx_desc` formats, queue state from `idpf_lib.c`, and descriptor definitions from `idpf_lan_txrx.h`.
- Risks/study notes: the TSO fragmentation guard in `idpf_chk_tso_segment` has visible fixed-size assumptions (`frag0`..`frag4`) that appear coupled to a specific `max_bufs` expectation; checksum fallback paths call `skb_checksum_help()` and then continue without checking its return value; RX parsing switches behavior based on `rxdids`, so descriptor-ID negotiation is critical for correctness.
