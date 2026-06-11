# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_phy.h

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_phy.h`
- Purpose: declaration header for PHY/MDIO helpers.
- Important symbols/config: `HW_ATL_PHY_ID_MAX`, prototypes for raw MDIO access, semaphore-protected register access, PHY detection, and PTP disable.
- Dependencies/integration: bridges generic driver code to Atlantic LLH register helpers and `aq_hw_s`.
- Risks/study notes: semantics of “valid” PHY ID and vendor register usage are defined in the C file, not here.
