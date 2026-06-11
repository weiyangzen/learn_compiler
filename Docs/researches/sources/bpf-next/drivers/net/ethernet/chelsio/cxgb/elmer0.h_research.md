# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/elmer0.h

Source group: `group-002428-b570d4b0184f`
Grouped report: `Docs/researches/groups/group-002428-b570d4b0184f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/elmer0.h`
- Purpose: register/bitfield header for the “Elmer0” sideband device used for GPIO, interrupt muxing, and MI1 MDIO/TPI access.
- Important symbols/configuration: register bases like `A_ELMER0_INT_ENABLE`, `A_ELMER0_INT_CAUSE`, `A_ELMER0_GPO`; MI1 config/address/data/op fields (`V_MI1_*`, `F_MI1_*`); simple GPIO bit constants `ELMER0_GP_BIT0`..`ELMER0_GP_BIT19`; MI1 direct/indirect op codes.
- Dependencies/integration: consumed by the main driver, PHY drivers, and PM3393/MY3126 reset paths to toggle LEDs, lasers, reset pins, and interrupt routing through TPI reads/writes.
- Risks/study notes: this is effectively a hardware ABI file; many callers use raw magic GPIO bits, so understanding board-specific wiring requires correlating these constants with per-board code rather than this header alone.
