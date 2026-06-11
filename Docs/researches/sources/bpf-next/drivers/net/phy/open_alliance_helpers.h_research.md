# Research: sources/bpf-next/drivers/net/phy/open_alliance_helpers.h

Source group: `group-002699-66196256ba9e`
Grouped report: `Docs/researches/groups/group-002699-66196256ba9e_research.md`

## `sources/bpf-next/drivers/net/phy/open_alliance_helpers.h`
- Purpose: Shared constants and prototypes for OPEN Alliance 1000BASE-T1 TDR helpers.
- Important symbols/config:
  - Defines activation/status/distance masks and enumerated status values for the HDD.TDR register.
  - `OA_1000BT1_HDD_TDR_DISTANCE_RESOLUTION_NOT_POSSIBLE` is the sentinel consumed by the C helpers.
- Dependencies:
  - Uses `GENMASK` in macros, so includers need the usual kernel bit helpers in scope indirectly.
- Integration role:
  - Acts as a device-agnostic semantic layer for drivers implementing OPEN Alliance cable diagnostics.
- Risks:
  - Comments describe distance units approximately in meters, while the C helper returns centimeters by multiplying by 100; consumers should follow the helper API, not the raw-field intuition.
- Study notes:
  - This header is reusable across vendors because it intentionally avoids binding to a specific register address.
