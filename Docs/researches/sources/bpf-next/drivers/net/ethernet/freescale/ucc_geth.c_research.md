# Research: sources/bpf-next/drivers/net/ethernet/freescale/ucc_geth.c

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/ucc_geth.c`
- Purpose: main QE UCC gigabit Ethernet MAC driver; owns probe/remove, phylink integration, QE/PRAM initialization, BD ring allocation, NAPI/IRQ RX-TX paths, suspend/resume, and timeout recovery.
- Important symbols/config: `ugeth_primary_info` seeds default hardware/firmware parameters; `ucc_geth_startup()` builds QE MURAM/PRAM state and issues `QE_INIT_TX_RX`; `ucc_geth_open()/close()` bind PHY + IRQ + NAPI; `ucc_geth_start_xmit()`, `ucc_geth_rx()`, `ucc_geth_tx()`, `ucc_geth_poll()` implement datapath; `ugeth_mac_link_up/down/config()` program MAC/UPSMR per phylink state.
- Dependencies/integration: tightly coupled to QE/UCC APIs (`qe_muram_alloc`, `qe_issue_cmd`, `ucc_fast_*`), Linux netdev/NAPI/phylink/of APIs, DMA mapping, and layout/macros from `ucc_geth.h`; single-queue operation is currently hardcoded by `ucc_geth_tx_queues()` / `ucc_geth_rx_queues()` returning `1` even though many structures are sized for 8 queues.
- Risks/study notes: ring index wrap uses `&(size - 1)` via `TX_RING_MOD_MASK` / `RX_RING_MOD_MASK`, but validation does not require power-of-two ring sizes, so non-power-of-two ethtool settings can corrupt indexing; `dma_map_single()` results are not checked; much error handling relies on later `ucc_geth_memclean()` unwind; older QE-specific PRAM layout and endianness rules are central to understanding behavior.
