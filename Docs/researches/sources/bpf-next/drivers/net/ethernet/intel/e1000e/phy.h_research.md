# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/phy.h

Source group: `group-002483-4dcf9f3d49f1`
Grouped report: `Docs/researches/groups/group-002483-4dcf9f3d49f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/phy.h`
- Purpose: public PHY header for `e1000e`; exposes PHY helper prototypes and defines the register map/bitfields used by `phy.c` and sibling driver files.
- Important symbols: API surface for PHY setup/reset/read/write/info functions; page encoding helpers `BM_PHY_REG`, `BM_PHY_REG_PAGE`, `BM_PHY_REG_NUM`; family-specific register constants for IGP/BM/HV/IFE/82577; `E1000_MAX_PHY_ADDR` and cable-length-related constants.
- Dependencies: requires `struct e1000_hw`, `enum e1000_phy_type`, `MAX_PHY_REG_ADDRESS`, `PHY_PAGE_SHIFT`, `BIT()`, and related core type definitions from broader `e1000e` headers.
- Integration role: acts as the contract layer between PHY implementation and the rest of the driver; it also centralizes the magic register numbers needed for per-generation PHY handling.
- Risks: synthetic register encoding macros are easy to misuse because they mix page bits and upper register bits into one offset; any mismatch between encoding and decoding logic would silently access wrong PHY registers.
- Study notes: useful to read alongside `phy.c`; many control paths in `phy.c` become much clearer once the page-selection, wakeup-page, and 82577/HV register defines are visible here.
