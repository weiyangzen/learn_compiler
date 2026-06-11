# Research: sources/bpf-next/drivers/usb/phy/phy-keystone.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-keystone.c`
- Purpose: Keystone USB PHY driver that layers one Keystone-specific clock bit over the generic PHY helper.
- Important symbols: `struct keystone_usbphy`, `keystone_usbphy_init`, `keystone_usbphy_shutdown`, `PHY_REF_SSP_EN`.
- Dependencies/configuration: uses `usb_phy_gen_create_phy()`, MMIO resource 0, and DT compatible `"ti,keystone-usbphy"`.
- Integration role: publishes a USB PHY device and toggles the PHY reference clock enable bit during init/shutdown.
- Risks: no extra error handling around the MMIO clock bit writes; otherwise intentionally minimal.
- Study notes: this is a good example of reusing `phy-generic` for nearly all functionality and adding only a tiny SoC-specific hook.
