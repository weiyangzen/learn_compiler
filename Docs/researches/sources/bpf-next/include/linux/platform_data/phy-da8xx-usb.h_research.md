# Research: sources/bpf-next/include/linux/platform_data/phy-da8xx-usb.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/phy-da8xx-usb.h`
Purpose: DA8xx USB PHY platform data. Key symbol: `struct da8xx_usb_phy_platform_data { struct regmap *cfgchip; }`. Depends on `regmap.h`; integration role is handing the PHY driver its CFGCHIP syscon. Risks/study: correctness depends entirely on the provided regmap targeting the right syscon block.
