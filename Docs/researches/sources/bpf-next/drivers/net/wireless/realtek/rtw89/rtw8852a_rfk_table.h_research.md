# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk_table.h

Source group: `group-002902-77828cf80ccd`
Grouped report: `Docs/researches/groups/group-002902-77828cf80ccd_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk_table.h`

Purpose: declaration-only manifest for every exported RFK table defined in `rtw8852a_rfk_table.c`. It gives other RTW89 source files typed access to the table catalog without exposing the underlying `struct rtw89_reg5_def` arrays.

Important symbols/configuration:
- Includes `phy.h`, which is the actual type/macro dependency boundary.
- Declares `extern const struct rtw89_rfk_tbl ..._tbl;` for each published table.
- Naming is systematic and mirrors the `.c` file exactly: feature family + mode/path/band suffix + `_tbl`.

Dependencies:
- Direct dependency on `phy.h` for `struct rtw89_rfk_tbl`.
- Indirect dependency on exact symbol generation by `RTW89_DECLARE_RFK_TBL(...)` in the companion `.c` file.

Integration role:
- Functions as the internal ABI/catalog header between RF calibration logic and this data file.
- Lets caller code select tables by feature (`tssi`, `dack`, `dpk`, `iqk`), by path (`a`, `b`, `ab`), by band (`2g`, `5g`), and by DBCC mode.

Risks:
- Pure declaration list means maintenance burden is sync accuracy: missing or stale externs will break linkage.
- The surface area is large, so renames/additions are easy to miss.
- No grouping comments beyond blank lines; consumers must already know which tables belong to which flow stage.

Study notes:
- This header is best read as an index to the calibration pipeline encoded in the `.c` file.
- The exported symbol inventory shows the supported execution dimensions clearly: path A/B, combined AB, non-DBCC vs DBCC, and multiple 5 GHz parameter sets.
