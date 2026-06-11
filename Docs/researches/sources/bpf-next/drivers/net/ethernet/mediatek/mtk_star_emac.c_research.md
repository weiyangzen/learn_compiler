# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_star_emac.c

Source group: `group-002547-a7ba5f5137ef`
Grouped report: `Docs/researches/groups/group-002547-a7ba5f5137ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_star_emac.c`
- Purpose: standalone driver for the MediaTek STAR Ethernet MAC, covering MMIO/regmap setup, DMA rings, MDIO, PHY management, NAPI RX/TX, stats, multicast hash filtering, suspend/resume, and DT probe.
- Important symbols/config: dense MAC/PHY/DMA register definitions; descriptor/ring structs `mtk_star_ring_desc`, `mtk_star_ring`; driver state `mtk_star_priv`; datapath helpers `mtk_star_ring_{pop_tail,push_head}`, DMA map/unmap helpers, `mtk_star_{enable,disable,rx,tx_poll}`, MDIO helpers, and platform `probe`.
- Dependencies: regmap/syscon, clk bulk APIs, DMA API, phylib/MDIO/of_mdio, NAPI, and standard netdev ops/ethtool.
- Integration role: separate Ethernet implementation from the netsys/PPE/WED path, but still part of the same Mediatek driver directory and DT-driven platform support.
- Risks/study notes: TX path only maps and submits the skb linear head while ring accounting considers fragments, so non-linear skb handling looks incomplete in this visible code; MDIO helpers ignore `phy_id`, suggesting a single-bus/single-target assumption; DMA ownership and descriptor reset ordering rely heavily on barriers and exact status-bit semantics.
