# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt8195.h

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt8195.h`
- Purpose: MT8195 HDMI PHY register and field definitions plus PLL math constants shared by the C backend.
- Important symbols/configuration: `PCW_DECIMAL_WIDTH`, `PLL_PREDIV`, `PLL_FBKDIV_HS3`, register blocks `HDMI_1_CFG_*`, `HDMI_1_PLL_CFG_*`, `HDMI_CTL_*`.
- Dependencies/integration: included only by `phy-mtk-hdmi-mt8195.c`; acts as the hardware contract for that implementation.
- Risks: several macros name reserved bits, which signals tight coupling to a specific hardware spec revision.
- Study notes: the fields are organized by analog lane config, PLL config, and top-level clock/control areas.
