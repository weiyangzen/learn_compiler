# Research: sources/bpf-next/include/linux/platform_data/s3c-hsotg.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/s3c-hsotg.h`
Purpose: Samsung wrapper platform data for DWC2 HSOTG. Key symbols: `enum dwc2_hsotg_dmamode`, `struct dwc2_hsotg_plat { dma, is_osc, phy_type, phy_init, phy_exit }`, and `dwc2_hsotg_set_platdata()`. Integration role is selecting DMA policy and external PHY bringup/teardown. Risks/study: `phy_type` is an untyped int here, so consumers must know the expected encoding.
