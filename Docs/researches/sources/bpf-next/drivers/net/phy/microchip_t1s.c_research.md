# Research: sources/bpf-next/drivers/net/phy/microchip_t1s.c

Source group: `group-002697-22c5d80705b2`
Grouped report: `Docs/researches/groups/group-002697-22c5d80705b2_research.md`

## `sources/bpf-next/drivers/net/phy/microchip_t1s.c`
- Purpose: PHY driver for Microchip 10BASE-T1S devices (LAN867x/LAN865x), mostly applying revision-specific configuration fixups, PLCA control, and a few special bus-access rules for OA-TC6/internal PHY variants.
- Important symbols: revision-specific fixup arrays such as `lan867x_revb1_fixup_*`, `lan865x_revb_fixup_*`, and `lan867x_revd0_fixup_*`; indirect config access helpers for LAN865x (`lan865x_revb_indirect_read`, offset generation, cfgparam writers); `lan86xx_plca_set_cfg()` toggles collision detection around PLCA mode.
- Dependencies: built on generic Clause 45 phylib helpers (`genphy_c45_plca_*`, `genphy_c45_oatc14_*`, `phy_{read,write,modify}_mmd`) and, for LAN865x internal PHY, direct `__mdiobus_c45_{read,write}` to bypass the normal Clause-22-indirect path.
- Integration role: exposes one driver per exact PHY revision, with different `config_init` entry points and selective overrides for PLCA, cable test, SQI, and MMD access. The file is primarily a hardware-fixup layer rather than a rich runtime driver.
- Risks: behavior is tightly coupled to app-note tables and revision IDs, so new revisions likely require new tables rather than graceful fallback; several helpers read existing cfg params but overwrite with computed values, implying “read” is mostly validation/context; direct C45 bus calls for LAN865x assume the Open Alliance transport can service them correctly.
- Study notes: Rev.D0 has explicit “link active selection” because CSMA/CD mode lacks autonegotiation; PLCA enablement also disables collision detection per app-note guidance.
