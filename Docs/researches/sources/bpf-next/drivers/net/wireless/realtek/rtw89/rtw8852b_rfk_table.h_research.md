# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk_table.h

Source group: `group-002904-cb58faa092bd`
Grouped report: `Docs/researches/groups/group-002904-cb58faa092bd_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk_table.h`
Purpose: declaration surface for the RFK tables defined in `rtw8852b_rfk_table.c`. It is the public interface that lets other compilation units reference the generated `rtw89_rfk_tbl` objects.

Important symbols/configuration:
- Include guard: `__RTW89_8852B_RFK_TABLE_H__`.
- Includes `phy.h`, which is the only visible dependency needed to make `struct rtw89_rfk_tbl` known.
- Exports one `extern const struct rtw89_rfk_tbl ..._tbl;` per table family in the `.c` file, preserving the same naming pattern:
  - AFE init
  - ADDC/DADC check tables
  - DACK stage tables
  - DPK tables
  - TSSI system/init/DCK/DAC/slope/alignment tables for A/B and band variants

Dependencies:
- Tight dependency on `phy.h` for type and macro ecosystem.
- Tight naming dependency on the `.c` file: every declared `_tbl` must match a `RTW89_DECLARE_RFK_TBL(...)` expansion there.

Integration role:
- Establishes the ABI-like symbol list for this table set inside the driver.
- Makes the RFK data tables linkable from calibration/orchestration code without exposing the raw `rtw89_reg5_def` arrays.

Risks:
- Manual, repetitive declaration list can drift from the `.c` definitions.
- No grouping comments, typedef aliases, or generated structure; consumers must already know which table to pick for path/band/stage.

Study notes:
- This header is effectively the manifest of available 8852B RFK scripts.
- Matching header declarations against `.c` definitions is a quick integrity check when adding or renaming tables.
