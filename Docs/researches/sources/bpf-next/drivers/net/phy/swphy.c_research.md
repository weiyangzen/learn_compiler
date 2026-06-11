# Research: sources/bpf-next/drivers/net/phy/swphy.c

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/swphy.c`
Purpose: software emulation of a fixed PHY’s Clause 22 register set from `struct fixed_phy_status`.
Important symbols/config: `struct swmii_regs` tables encode speed/duplex capability bit patterns; `swphy_validate_state()` checks representability; `swphy_read_reg()` synthesizes BMCR/BMSR/LPA/STAT1000/ESTATUS and deliberately rejects Clause 45-over-Clause 22 emulation.
Dependencies/integration: used by fixed-PHY support, relies on `linux/phy_fixed.h` status representation.
Risks/study notes: only a small register subset is modeled; unsupported regs return `0xffff` or `-1`, so consumers must not expect a full PHY image; speed validation only matters when link is up.
