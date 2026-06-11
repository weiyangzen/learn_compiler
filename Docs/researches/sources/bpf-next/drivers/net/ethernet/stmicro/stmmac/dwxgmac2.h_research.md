# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwxgmac2.h

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwxgmac2.h`
Purpose: register map and descriptor bit definitions for Synopsys XGMAC2/3-class STMMAC hardware, including MAC/MTL/DMA blocks, RSS/L3-L4 filtering, PPS, safety, and descriptor formats. Important symbols include `XGMAC_*` register offsets, feature bits (`XGMAC_HWFEAT_*`), descriptor fields (`XGMAC_TDES*`, `XGMAC_RDES*`), and exported ops objects `dwxgmac210_ops`, `dwxlgmac2_ops`, `dwxgmac210_dma_ops`, `dwxgmac210_desc_ops`. It depends on `common.h` for `BIT`, `GENMASK`, `FIELD_PREP`, DMA AXI masks, and LPI definitions; study it as the hardware contract consumed by `dwxgmac2_core.c`, `dwxgmac2_dma.c`, `dwxgmac2_descs.c`, FPE/EST/PTP code, and ethtool register dumps. Risks/study notes: this file is ABI-like for MMIO programming, so bit mistakes propagate widely; `XMGAC_L3_ADDR3` appears to be a typo among `XGMAC_L3_ADDR*` defines and is worth checking against users.
