# Research: sources/bpf-next/drivers/phy/samsung/phy-samsung-usb2.h

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-samsung-usb2.h`
- Purpose: shared ABI between Samsung USB2 PHY core and SoC-specific implementation files.
- Important symbols: `samsung_usb2_phy_instance`, `samsung_usb2_phy_driver`, `samsung_usb2_common_phy`, `samsung_usb2_phy_config`; config supports per-PHY `power_on/off`, `rate_to_clk`, `has_mode_switch`, `has_refclk_sel`.
- Dependencies/config: pulls in clk, regmap, regulator, spinlock, and generic PHY headers; exports config objects for six SoC families.
- Integration role: defines the contract used by `phy-samsung-usb2.c` and by unseen SoC config sources.
- Risks/study notes: `label` is mutable `char *`, not `const char *`; `int_cnt/ext_cnt` exist in instances but are unused in the visible core, so their meaning is elsewhere.
