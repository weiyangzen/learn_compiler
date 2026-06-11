# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/sge.c

Source group: `group-002431-156ab68b6a42`
Grouped report: `Docs/researches/groups/group-002431-156ab68b6a42_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/sge.c`
- Purpose: core Scatter/Gather Engine datapath for T3. It owns queue-set lifecycle, DMA ring management, Ethernet/offload/control Tx, Rx buffer handling, response processing, interrupt/NAPI paths, and SGE start/stop/timer maintenance.
- Important symbols/configuration: `TXQ_ETH/TXQ_OFLD/TXQ_CTRL` define queue roles; `tx_desc`, `rx_desc`, `rsp_desc` are HW ring formats; `tx_sw_desc`/`rx_sw_desc` hold software metadata; `flit_desc_map`, `sgl_len()`, `flits_to_desc()` encode WR packing rules; `FL0_PG_CHUNK_SIZE`, `FL1_PG_CHUNK_SIZE`, `SGE_RX_COPY_THRES`, `SGE_RX_PULL_LEN`, `USE_GTS` shape Rx/Tx behavior. `USE_GTS` is compiled as `0`, so most doorbell logic uses unconditional ringing rather than sleep/wake tracking.
- Key flows: Rx refill and recycling are handled by `refill_fl()`, `recycle_rx_buf()`, `get_packet()`, `get_packet_pg()`. Ethernet Tx runs through `t3_eth_xmit()` and `write_tx_pkt_wr()`. Offload/control Tx use `t3_offload_tx()`, `ofld_xmit()`, `ctrl_xmit()`, and restart workers. `process_responses()` is the main Rx/credit/event loop and feeds `rx_eth()` or offload delivery.
- Dependencies: Linux skb/DMA/NAPI/timer/workqueue APIs; register access via `t3_write_reg()`/`t3_read_reg()`; SGE bitfields from `sge_defs.h`; CPL/work-request layouts from `t3_cpl.h`; firmware context/token constants from `firmware_exports.h`; adapter/queue structs from `common.h`.
- Integration role: this is the runtime bridge between kernel networking/offload APIs and the hardware contexts initialized in `t3_hw.c`. It consumes response descriptors, updates Tx completion state, and emits work requests in hardware-specific layouts.
- Risks: correctness depends on ring wrap/generation-bit handling, DMA map/unmap symmetry, page-chunk reference counting, and barrier placement (`dma_wmb()`, `wmb()`, `rmb()`). `unmap_skb()` reconstructs SGL state across descriptors, so metadata corruption would leak or double-unmap DMA mappings. Offload queue selection is encoded in `skb->priority`, which is compact but easy to misuse.
- Study notes: trace one queue set end-to-end through `t3_sge_alloc_qset()`, `t3_eth_xmit()`, `process_responses()`, and `t3_free_qset()`. Compare immediate-data Tx vs SGL Tx, and skb-backed Rx vs page-chunk Rx/LRO paths.
