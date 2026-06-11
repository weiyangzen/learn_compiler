# Research: sources/bpf-next/drivers/net/phy/open_alliance_helpers.c

Source group: `group-002699-66196256ba9e`
Grouped report: `Docs/researches/groups/group-002699-66196256ba9e_research.md`

## `sources/bpf-next/drivers/net/phy/open_alliance_helpers.c`
- Purpose: Small helper library translating OPEN Alliance 1000BASE-T1 TDR diagnostic register values into ethtool-facing results.
- Important symbols/config:
  - `oa_1000bt1_get_ethtool_cable_result_code()` maps TDR status and “resolution not possible” distance to standardized ethtool cable result codes.
  - `oa_1000bt1_get_tdr_distance()` converts encoded distance to centimeters or `-ERANGE`.
- Dependencies:
  - Depends on bit definitions from `open_alliance_helpers.h` and ethtool netlink result enums.
- Integration role:
  - Exported GPL symbols intended for reuse by individual PHY drivers that implement the actual register access.
- Risks:
  - Only translates values; drivers must still know when their device’s TDR register is valid and what register offset contains it.
- Study notes:
  - This file is intentionally thin; the companion header carries most protocol meaning.
