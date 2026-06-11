# Research: sources/bpf-next/drivers/phy/hisilicon/phy-hi6220-usb.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/hisilicon/phy-hi6220-usb.c`
- Purpose: Minimal Hi6220 USB PHY driver using a peripheral syscon to reset the block and toggle basic OTG/VBUS/suspend bits.
- Important symbols/configuration: `struct hi6220_priv`, `hi6220_phy_init()`, `hi6220_phy_setup()`, `EYE_PATTERN_PARA`. The driver’s `.init` is effectively “start,” and `.exit` powers the PHY down into `SIDDQ`.
- Dependencies/integration: Single syscon phandle `hisilicon,peripheral-syscon`, generic PHY provider, no clocks or regulators.
- Risks/study notes: Very small surface area; behavior is dominated by magic register constants. Because `hi6220_phy_init()` is called in probe, reset is applied once before any PHY consumer interaction.
