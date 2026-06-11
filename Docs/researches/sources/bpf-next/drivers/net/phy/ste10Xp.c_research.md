# Research: sources/bpf-next/drivers/net/phy/ste10Xp.c

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/ste10Xp.c`
Purpose: basic PHY driver for STMicroelectronics STe101p/100p parts.
Important symbols/config: `ste10Xp_config_init()` issues BMCR reset and busy-polls until completion; `ste10Xp_config_intr()` and `ste10Xp_handle_interrupt()` use `MII_XCIIS`/`MII_XIE` with `MII_XIE_DEFAULT_MASK`.
Dependencies/integration: thin phylib wrapper with two `phy_driver` entries and standard suspend/resume.
Risks/study notes: reset loop has no timeout, so a wedged PHY could spin indefinitely; otherwise behavior is straightforward.
