# Research: sources/bpf-next/drivers/net/phy/vitesse.c

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/vitesse.c`
Purpose: multi-PHY Vitesse/Microsemi driver covering older VSC82xx and newer VSC73xx/VSC738x/VSC739x/VSC8662 parts, including page access, skew, downshift, in-band control, MDIX, and interrupt support.
Important symbols/config: notable helpers are `vsc824x_config_init()`/`vsc8601_config_init()` for RGMII skew, `vsc8662_config_inband()` for MAC-side AN bypass, `vsc73xx_*downshift*()` ethtool tunables, `vsc73xx_mdix_*()`, and several `vsc738x/vsc739x` init sequences full of undocumented register writes.
Dependencies/integration: uses phylib, ethtool tunables, page read/write hooks, and a large `phy_driver` table keyed by many PHY IDs.
Risks/study notes: many initialization sequences are opaque “application note” magic; some config paths ignore intermediate write errors because helpers return `void` or do not check all writes; forced 10/100 configuration uses reserved-page auto-cross logic that is easy to regress.
