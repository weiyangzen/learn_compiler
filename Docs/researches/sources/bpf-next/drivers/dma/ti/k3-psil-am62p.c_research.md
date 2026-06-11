# Research: sources/bpf-next/drivers/dma/ti/k3-psil-am62p.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-psil-am62p.c`
Defines PSI-L maps for AM62PX/J722S-style SoCs via `am62p_ep_map`, again as static RX/TX endpoint configuration tables. Notable content is the much larger CSI2RX source map, including duplicated `0x5000-0x501f` ranges and additional `0x5100/0x5200/0x5300` blocks labeled for extra CSI receivers on J722S. Integration role: shared map for both `AM62PX` and `J722S` in `k3-psil.c`. Risks/study points: because this is declarative data, any wrong thread ID silently misroutes DMA clients; the duplicated CSI ranges are worth validating against hardware docs rather than assuming accidental duplication.
