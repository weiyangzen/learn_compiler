# Research: sources/bpf-next/drivers/net/phy/bcm7xxx.c

Source group: `group-002693-9b00589ca3b9`
Grouped report: `Docs/researches/groups/group-002693-9b00589ca3b9_research.md`

## `sources/bpf-next/drivers/net/phy/bcm7xxx.c`
- Purpose: large Broadcom internal PHY family driver covering multiple process generations (40nm/28nm/16nm), EPHY/GPHY variants, AFE tuning, EEE/APD/downshift, custom MMD emulation for limited hardware, and stats retention across suspend.
- Important symbols/config: `struct bcm7xxx_phy_priv` holds stats shadow storage. The major init paths are `bcm7xxx_28nm_config_init()`, `bcm7xxx_28nm_ephy_config_init()`, `bcm7xxx_16nm_ephy_config_init()`, and older `bcm7xxx_config_init()`. Macros `BCM7XXX_28NM_GPHY/EPHY`, `BCM7XXX_40NM_EPHY`, `BCM7XXX_16NM_EPHY` generate driver table entries.
- Dependencies: many `bcm-phy-lib.h` helpers for AFE/MISC/shadow/register tuning, EEE, APD, downshift, jumbo enable, and stats export. Uses generic phylib AN/status/suspend, optional clock enablement via `devm_clk_get_optional_enabled()`.
- Integration role: central driver for many SoC-integrated Broadcom PHY IDs. It extends phylib with custom `.read_mmd/.write_mmd` on 28nm EPHYs because those parts lack real Clause 45 support but expose shadowed equivalents.
- Risks: highly revision-specific magic values dominate the AFE paths. Wrong revision/patch decoding or reusing sequences on nearby silicon would be risky. Several init flows intentionally perform dummy reads after reset to work around MDIO bring-up issues; missing that ordering would break access.
- Study notes: read this as a collection of hardware recipes keyed by silicon revision, not as a uniform driver. The suspend path preserves stats shadow before generic suspend, which matters if later analysis depends on ethtool counters surviving low power transitions.
