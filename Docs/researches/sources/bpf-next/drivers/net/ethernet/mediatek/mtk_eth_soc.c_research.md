# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_eth_soc.c

Source group: `group-002546-9908dea6eba1`
Grouped report: `Docs/researches/groups/group-002546-9908dea6eba1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_eth_soc.c`
Purpose: main MediaTek SoC Ethernet driver implementation. It covers SoC descriptor tables, MDIO access, phylink MAC operations, DMA ring management, RX/TX/NAPI paths, XDP/page-pool support, HW LRO, interrupt handling, reset/recovery, probe/remove, and SoC match data.

Important symbols/configuration: `struct mtk_reg_map` instances (`mtk_reg_map`, `mt7628_reg_map`, `mt7986_reg_map`, `mt7988_reg_map`) abstract per-SoC register layout; `mtk_phylink_ops` and `rt5350_phylink_ops` define MAC behavior; DMA helpers (`mtk_tx_set_dma_desc_v1/v2`, `mtk_tx_map`, `mtk_poll_rx`, `mtk_poll_tx_*`) implement the packet path; `mtk_xdp_*` and page-pool helpers add XDP fast path; `mtk_hw_init`, `mtk_dma_init`, `mtk_pending_work`, and `mtk_hw_check_dma_hang` are the key bring-up/recovery logic; SoC descriptors (`mt7621_data`, `mt7988_data`, etc.) encode capabilities, descriptor sizes, IRQ masks, PPE count, and buffer limits.

Dependencies: heavy kernel networking integration is visible: phylink, phylib/MDIO, regmap/syscon, NAPI, page_pool, XDP, DIM, DSA, metadata dst, runtime PM, clocks, reset control, genalloc SRAM, ethtool, workqueues, and the local WED/PPE modules (`mtk_wed.h`, `mtk_ppe_*`). `mtk_eth_path.c` is invoked from `.mac_config` to realize interface routing.

Integration role: this is the central driver body. Probe wires syscon handles, clocks, IRQs, SGMII PCS, optional SRAM/WED/PPE, then creates one netdev per MAC child node. Open/stop coordinate shared DMA engine lifetime across multiple MAC netdevs. The SoC data tables at the bottom are the compatibility layer that keeps most logic generic.

Risks: the driver multiplexes multiple MACs over shared DMA rings, so state transitions (`dma_refcnt`, queue stop/wake, reset paths) are concurrency-sensitive; reset handling is complex and touches PPE/WED/DSA/PHY state, so partial failure can strand devices mid-recovery; RX/TX descriptor formats vary by netsys generation, and wrong `desc_size`/bitfield pairing would corrupt DMA; XDP is intentionally disabled with HW LRO and with oversize MTU, indicating incompatible fast paths; several teardown paths allocate multiple resources incrementally, so error unwinding correctness is critical.

Study notes: the best reading order is probe/SoC tables first, then phylink `.mac_config`, then DMA ring alloc/free, then RX/TX datapaths, then reset monitor/recovery. The SoC capability flags drive nearly every branch, so understanding `eth->soc->caps`, `version`, and the per-generation register maps is essential.
