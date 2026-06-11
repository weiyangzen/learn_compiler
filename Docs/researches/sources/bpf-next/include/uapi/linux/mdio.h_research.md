# Research: sources/bpf-next/include/uapi/linux/mdio.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/mdio.h`
- Purpose: large constant/bitfield registry for MDIO clause 22/45 PHY management, including registers, device IDs, speed/type fields, EEE, BASE-T1, LASI, and USXGMII status.
- Important symbols: `MDIO_MMD_*`, generic register numbers (`MDIO_CTRL1`, `MDIO_STAT1`, etc.), huge sets of capability/status bit masks, `MDIO_PHY_ID_*`, and helper `mdio_phy_id_c45()`.
- Dependencies/configuration: builds on `linux/mii.h`; many macros reuse MII-layer constants such as `BMCR_*`, `BMSR_*`, `ADVERTISE_*`, `LPA_*`, `GENMASK`, `BIT`.
- Integration role: shared vocabulary for kernel/user tooling that inspects or configures PHYs through MDIO, especially clause 45 addressing and register interpretation.
- Risks: very easy to misuse because register meanings depend on MMD and PHY technology; some names are kept for backward compatibility even when more specific PMA/PCS names are preferred.
- Study notes: do not read this linearly. Group it into address model, base registers, media-specific extensions, AN/EEE, BASE-T1, interrupt/LASI, and finally clause-45 PHY-ID encoding.
