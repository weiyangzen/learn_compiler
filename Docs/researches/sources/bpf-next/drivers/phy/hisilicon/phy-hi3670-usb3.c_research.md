# Research: sources/bpf-next/drivers/phy/hisilicon/phy-hi3670-usb3.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/hisilicon/phy-hi3670-usb3.c`
- Purpose: USB 3.1 PHY provider for Kirin 970 with explicit USB3 CR-bus access, TCA setup, refclk source selection, fake VBUS signaling, and vendor TX boost/eye tuning.
- Important symbols/configuration: `struct hi3670_priv`, CR helpers `hi3670_phy_cr_read/write()`, `hi3670_config_phy_clock()`, `hi3670_config_tca()`, `hi3670_phy_set_params()`, `hi3670_phy_init()/exit()`. DT properties `hisilicon,eye-diagram-param` and `hisilicon,tx-vboost-lvl` override defaults.
- Dependencies/integration: Uses four syscon/regmap domains (`peri_crg`, `pctrl`, `sctrl`, parent `usb31misc`), generic PHY, and assumes the PHY node is a child of the USB3 OTG BC syscon node.
- Risks/study notes: CR-bus operations rely on repeated manual clock pulses and ACK polling; timeout handling is present but retries are limited. Clock-source selection depends on deep-sleep status (`USB_CLK_SELECTED`) and can flip between ABB and pad reference paths.
