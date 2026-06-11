# Research: sources/bpf-next/drivers/net/phy/marvell.c

Source group: `group-002695-f903ce3afc91`
Grouped report: `Docs/researches/groups/group-002695-f903ce3afc91_research.md`

## `sources/bpf-next/drivers/net/phy/marvell.c`
- Purpose: large Clause 22 Marvell PHY driver covering many 10/100/1000 parts and switch-embedded PHYs. It centralizes page-based register access, autoneg/status handling, errata workarounds, WOL, LEDs, cable diagnostics, hwmon temperature support, tunables, and per-PHY registration in `marvell_drivers[]`.
- Important symbols/config: page selectors (`MII_MARVELL_*_PAGE`), interrupt regs (`MII_M1011_IEVENT/IMASK`), downshift controls for 1011/1111 families, RGMII delay bits, VCT5/VCT7 cable-test register sets, WOL/LED/temp sensor registers, `struct marvell_priv` for stats/hwmon/cable-test state, and `marvell_hw_stats[_simple]`.
- Dependencies: uses phylib heavily (`genphy_*`, `phy_*`, `phy_modify_paged*`, ethtool tunables/stats, WOL, cable test APIs, `phy_port` attach hooks). OF support is optional via `marvell,reg-init`. HWMON support is gated by `CONFIG_HWMON`.
- Integration role: binds many PHY IDs via `module_phy_driver()`. Shared helpers implement common behaviors, while model-specific `config_init`, `config_aneg`, `resume`, cable-test, hwmon, and LED hooks tailor quirks. `m88e1510_attach_mii_port()` exposes serdes-side port capabilities to SFP/phylink-like consumers.
- Risks: this file is page-state sensitive; several paths intentionally leave the fiber page selected, so careless “restore page 0” changes can break combo PHYs. Many init paths write undocumented or errata “magic” values. Cable test and temp paths rely on timing/delays and repeated MDIO transactions. Stats are accumulative snapshots over wrapping HW counters.
- Study notes: track families by callback selection in `marvell_drivers[]`; then trace shared flows (`marvell_config_aneg`, `marvell_read_status`, `marvell_suspend/resume`). The most behavior-dense areas are combo copper/fiber handling, VCT diagnostics, and `CONFIG_HWMON` blocks.
