# Research: sources/bpf-next/drivers/net/phy/marvell10g.c

Source group: `group-002695-f903ce3afc91`
Grouped report: `Docs/researches/groups/group-002695-f903ce3afc91_research.md`

## `sources/bpf-next/drivers/net/phy/marvell10g.c`
- Purpose: Clause 45 driver for Marvell Alaska X/M multi-gig PHYs (`88X3310`, `88X3340`, `88E2110`, `88E2111`) supporting copper/fiber link selection, MACTYPE/host-side serdes modes, downshift, EDPD, WOL, hwmon, and interface adaptation across SGMII/2.5G/5G/10G modes.
- Important symbols/config: PMA/PCS/VEND2 register maps (`MV_PMA_*`, `MV_PCS_*`, `MV_V2_*`), `struct mv3310_chip` strategy table for chip-family differences, `struct mv3310_mactype` mapping host-side mode semantics, `struct mv3310_priv` runtime state, firmware-version helpers (`MV_VERSION`), and match helpers that distinguish 1-port vs 4-port and 2110 vs 2111 variants.
- Dependencies: relies on Clause 45 phylib (`genphy_c45_*`, MMD reads/writes, PMA ability parsing), `phy_port` attachment, ethtool tunables, hwmon, WOL, and `phy_read_mmd_poll_timeout()`. Driver data selects chip-specific behavior.
- Integration role: `mv3310_probe()` validates mandatory MMDs, reads firmware version, powers the PHY down by default, initializes hwmon, and seeds supported host interfaces. `mv3310_config_init()` powers up, optionally reprograms MACTYPE from `host_interfaces`, derives possible interfaces, and enables EDPD/downshift. `mv3310_read_status()` chooses fiber-vs-copper view and updates `phydev->interface` dynamically for rate-matching vs switched-serdes modes.
- Risks: link behavior depends on opaque firmware revision; some features are explicitly gated (`has_downshift`). MACTYPE changes trigger resets and serdes reinit, so mismatched host capabilities can cause bring-up failures. Interface reporting is dynamic and tied to current speed, which can surprise upper layers if assumptions are static.
- Study notes: understand this file around three abstractions: chip-family vtable (`mv3310_chip`), MACTYPE selection/validation, and status/interface translation. The combo-port priority rule is documented in the header comment and explains many later decisions.
