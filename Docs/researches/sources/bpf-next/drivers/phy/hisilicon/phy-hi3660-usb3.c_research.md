# Research: sources/bpf-next/drivers/phy/hisilicon/phy-hi3660-usb3.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/hisilicon/phy-hi3660-usb3.c`
- Purpose: USB 3.0 PHY provider for Hi3660. It sequences syscon-managed resets, clocks, isolation, fake VBUS valid, and vendor eye-diagram tuning.
- Important symbols/configuration: `struct hi3660_priv`, `hi3660_phy_init()`, `hi3660_phy_exit()`, `HI3660_USB_DEFAULT_PHY_PARAM`. DT property `hisilicon,eye-diagram-param` overrides the default tuning value.
- Dependencies/integration: Requires multiple syscon regmaps (`pericrg`, `pctrl`, parent OTG BC node), generic PHY, and subnode placement under the USB BC syscon node.
- Risks/study notes: The driver only implements `.init`/`.exit`; power management is effectively delegated to surrounding blocks. The sequence is register-heavy and timing-sensitive, especially reset deassert and fake VBUS staging.
