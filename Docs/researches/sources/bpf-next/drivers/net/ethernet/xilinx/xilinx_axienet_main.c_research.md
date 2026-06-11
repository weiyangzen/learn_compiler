# Research: sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_axienet_main.c

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_axienet_main.c`
- Purpose/integration: main Xilinx Axi Ethernet netdev driver; probes DT-described MAC/DMA blocks, manages phylink/PCS/MDIO hookup, supports two TX/RX backends (`legacy` BD-ring DMA vs `dmaengine` scatter-gather path), and exposes ethtool, NAPI, IRQ, multicast, MTU, pause, coalescing, and stats operations.
- Important symbols/config: ring defaults and limits (`TX_BD_NUM_DEFAULT`, `RX_BD_NUM_DEFAULT`, `TX_BD_NUM_MAX`, `RX_BD_NUM_MAX`), option table `axienet_options[]` mapping feature bits to MAC registers, DMA CR helpers (`axienet_calc_cr`, `axienet_update_coalesce_{rx,tx}`), phylink/PCS ops, and DT knobs such as `xlnx,txcsum`, `xlnx,rxcsum`, `xlnx,rxmem`, `xlnx,switch-x-sgmii`, `xlnx,phy-type`, `pcs-handle`, `dmas`, `axistream-connected`.
- Dependencies/study notes: relies heavily on `xilinx_axienet.h` for register layout and helper macros, Linux networking (`net_device_ops`, NAPI, phylink, ethtool, DIM), DMA APIs, and optional clock framework; probe contains key bring-up logic for clock enable, DMA width autodetect, IRQ sourcing, MAC address sourcing, and MDIO/phylink creation.
- Risks: `axienet_open()` overwrites `axienet_device_reset()`’s return value and can continue after reset failure; `axienet_start_xmit_dmaengine()` advances `tx_ring_head` before SG prep/map and never rolls it back on error; dmaengine stop/free path drops ring wrapper objects without visible skb/DMA cleanup; `axienet_ethtools_get_ethtool_stats()` fills sparse/out-of-range indices (`data[10]`) inconsistent with the 9 exported stat strings.
