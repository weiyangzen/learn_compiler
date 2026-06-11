# Research: sources/bpf-next/drivers/net/fddi/skfp/hwmtm.c

Source group: `group-002679-4b7ba8dc515b`
Grouped report: `Docs/researches/groups/group-002679-4b7ba8dc515b_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/hwmtm.c`
Purpose: hardware module transmit/receive engine for descriptor rings, BMU interaction, interrupt service, SMT mbuf pooling, and LAN/SMT data-path crossover.

- Important symbols/functions: `mac_drv_init`, `init_driver_fplus`, `init_fddi_driver`, `fddi_isr`, `process_receive`, `hwm_rx_frag`, `hwm_tx_init`, `hwm_tx_frag`, `mac_drv_clear_rx_queue`, `mac_drv_clear_tx_queue`, `mac_drv_repair_descr`, plus internal ring helpers `init_descr_ring`, `repair_txd_ring`, `repair_rxd_ring`.
- Dependencies: heavy use of `supern_2.h` descriptor/register definitions, `smc->hw.fp` queue state, `ADDR()/outpd()/inpw()`, DMA hooks (`mac_drv_virt2phys`, `dma_master`, `dma_complete`), OS callbacks (`mac_drv_rx_complete`, `mac_drv_tx_complete`, `mac_drv_clear_rxd`, `mac_drv_requeue_rxd`), and SMT callbacks (`smt_received_pack`, `ev_dispatcher`).
- Integration role: this is the core dataplane implementation. It allocates descriptor memory, initializes BMU rings, services receive/transmit interrupts, validates and classifies frames, hands LLC frames to OS callbacks, and loops SMT/NSA/BEACON traffic into SMT or LLC paths depending on mode flags.
- Key behavior: receive path parses fragment chains, checks BMU status bits, rejects self-sent frames via source address comparison, distinguishes LLC vs SMT/NSA/BEACON by `rfsw` and FC byte, and either completes to OS or requeues descriptors. Transmit path supports both LAN TX and local SMT loopback in the same frame.
- Risks: very stateful ring accounting (`tx_free/used`, `rx_free/used`, `curr_get/put`) with many compile-time variants. Error recovery explicitly patches OWN bits and restarts BMUs. The receive path mixes raw descriptor status masks from multiple naming schemes (`RX_*`, `RD_S_*`) and depends on exact hardware errata handling.
- Study notes: follow one descriptor lifecycle end-to-end: `init_*_ring` -> `hwm_*_frag` -> interrupt -> `process_receive`/`mac_drv_clear_txd` -> OS callback or requeue. The comments document several hardware bugs and are worth reading alongside the code.
