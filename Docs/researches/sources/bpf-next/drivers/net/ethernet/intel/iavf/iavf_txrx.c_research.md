# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_txrx.c

Source group: `group-002493-1251688c7ceb`
Grouped report: `Docs/researches/groups/group-002493-1251688c7ceb_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_txrx.c`
- Purpose: core Tx/Rx datapath implementation: descriptor allocation/free, NAPI polling, checksum/hash/VLAN processing, adaptive interrupt moderation, DMA mapping, TSO/checksum offload, and Rx timestamp extraction.
- Important symbols: `iavf_clean_tx_irq()` and `iavf_clean_rx_irq()` are the main completion loops; `iavf_update_itr()` implements adaptive interrupt throttling; `iavf_flex_rx_tstamp()` extracts Rx hardware timestamps from flex descriptors; `iavf_tso()`, `iavf_tx_enable_csum()`, `iavf_create_tx_ctx()`, and `iavf_tx_map()` build Tx context/data descriptors.
- Dependencies/configuration: depends on descriptor/layout macros from `iavf_type.h` and `iavf_txrx.h`, register macros from `iavf_register.h`, `libeth/libie` helpers for Rx queues and packet-type parsing, tracepoints, and optional PTP helpers.
- Integration role: this is the runtime bridge between kernel networking APIs (`napi`, `skb`, GRO, netdev queues) and VF hardware queues/MMIO doorbells. It also consumes PTP state by checking `ring->flags & IAVF_TXRX_FLAGS_HW_TSTAMP` and `ring->ptp`.
- Risks: multiple concurrency/ordering points rely on barriers (`dma_rmb`, `smp_rmb`, `smp_mb`, `wmb`); Rx timestamping only works on flex descriptors and only if cached PHC time stays fresh; DMA map failure path is manual and easy to regress; tunneling/TSO logic has many protocol branches and fallback paths.
- Study notes: read the Rx path in order `iavf_clean_rx_irq()` -> `iavf_extract_*_rx_fields()` -> `iavf_process_skb_fields()` -> `iavf_receive_skb()`. For Tx, read `iavf_xmit_frame_ring()` -> offload prep -> `iavf_tx_map()`. This file is where most performance-sensitive behavior lives.
