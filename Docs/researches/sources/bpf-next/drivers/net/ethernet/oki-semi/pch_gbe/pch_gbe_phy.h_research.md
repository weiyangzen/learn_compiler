# Research: sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_phy.h

Source group: `group-002609-3f0059446be0`
Grouped report: `Docs/researches/groups/group-002609-3f0059446be0_research.md`

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_phy.h`
- Purpose: public header for PHY helper routines and PHY register-space sizing constants.
- Important symbols/configuration: `PCH_GBE_PHY_REGS_LEN=32`, `PCH_GBE_PHY_RESET_DELAY_US=10`, plus prototypes for ID, MIIM access, reset/power, RGMII setup, init settings, and hibernation control.
- Integration role: consumed by `pch_gbe_main.c` and `pch_gbe_ethtool.c`; it is the narrow interface to PHY handling for the rest of the driver.
- Risks: minimal; only API surface.
- Study notes: useful map for identifying which PHY operations are centralized in `pch_gbe_phy.c`.
