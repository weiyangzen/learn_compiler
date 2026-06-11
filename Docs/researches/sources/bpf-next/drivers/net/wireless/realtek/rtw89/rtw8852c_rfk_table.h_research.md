# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_rfk_table.h

Source group: `group-002907-8c56f4d2d4af`
Grouped report: `Docs/researches/groups/group-002907-8c56f4d2d4af_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_rfk_table.h`

- Purpose: declaration header for the RTW8852C RF calibration tables exported from the companion `.c` file.
- Important symbols/configuration:
  - Includes `phy.h`, which must provide `struct rtw89_rfk_tbl`.
  - Declares one `extern const struct rtw89_rfk_tbl ..._tbl;` per table generated in the `.c` file.
  - Naming mirrors the source exactly, preserving calibration phase/path/band distinctions such as `rtw8852c_tssi_set_aligk_default_defs_6g_b_tbl`.
- Dependencies:
  - Consumers include this header to reference chip-specific RFK tables without seeing the underlying raw arrays.
  - The header depends on consistent macro expansion in the `.c` file: each `RTW89_DECLARE_RFK_TBL(name)` must produce a symbol matching the declared `name##_tbl`.
- Integration role:
  - This is the ABI boundary inside the driver for RFK table lookup. Control logic can stay generic and bind to chip-specific tables through these externs.
  - It centralizes symbol visibility, making the `.c` file a pure definition unit and this header the access surface.
- Risks:
  - Manual extern list must stay synchronized with the `.c` file; missing or stale declarations will break build/link integration.
  - The long flat declaration list is easy to drift when adding new bands/path variants.
  - No grouping comments or ordering constraints are documented, so maintainers must rely on naming consistency.
- Study notes:
  - Use this file as the index for the calibration dataset: it shows the full exported surface area more clearly than the implementation file.
  - The declaration order also reveals the driver’s major RFK domains: DACK/DRCK/IQK/DPK first, then a large TSSI configuration/calibration/control block.
