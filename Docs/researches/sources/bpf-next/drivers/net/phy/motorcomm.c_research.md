# Research: sources/bpf-next/drivers/net/phy/motorcomm.c

Source group: `group-002697-22c5d80705b2`
Grouped report: `Docs/researches/groups/group-002697-22c5d80705b2_research.md`

## `sources/bpf-next/drivers/net/phy/motorcomm.c`
- Purpose: large multi-chip Motorcomm PHY driver covering YT8511, YT8521, YT8531, YT8531S, and YT8821 with support for extended-register access, combo UTP/fiber arbitration, RGMII delay tuning, WOL, LED hardware control, and YT8821 2.5G setup.
- Important symbols: `ytphy_{read,write,modify}_ext*()` implement extended-register paging; `struct yt8521_priv` tracks combo-mode media state; `ytphy_rgmii_delays[]` maps DT ps values to register encodings; `yt8521_*` functions handle dual UTP/fiber register spaces; `yt8821_*` functions configure serdes/UTP analog tuning and rate-matching behavior.
- Dependencies: heavily uses phylib core helpers, OF/DT properties, ethtool WOL/LED APIs, and page-selection primitives. Combo-mode handling relies on careful MDIO bus locking and explicit page switching.
- Integration role: registers one `phy_driver` per chip family. YT8521/YT8531S are dual-space combo devices, YT8531 is simpler RGMII copper, and YT8821 adds 2.5G-specific serdes/analog init and interface switching between SGMII and 2500BASE-X.
- Risks: page arbitration and stateful `priv->reg_page` handling are easy to break and are spread across config/read/aneg paths; `yt8521_adjust_status()` returns errors but callers ignore them, so LPA/pause read failures can be silently lost; many chip behaviors are DT-driven, so incorrect properties directly alter clock inversion, delays, drive strength, or sync clock output.
- Study notes: the combo PHY logic treats UTP as higher-priority during arbitration, then latches the winning media into `priv->reg_page`; YT8821 dynamically updates `phydev->interface` based on negotiated speed in auto BX2500/SGMII mode.
