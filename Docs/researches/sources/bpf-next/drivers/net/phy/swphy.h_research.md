# Research: sources/bpf-next/drivers/net/phy/swphy.h

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/swphy.h`
Purpose: header for the software PHY emulator.
Important symbols/config: declares `swphy_validate_state()` and `swphy_read_reg()` against opaque `struct fixed_phy_status`.
Dependencies/integration: consumed by fixed-PHY code; no standalone logic.
Risks/study notes: purely declarative, but this is the narrow API surface for software MII emulation.
