## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk_table.c`

Purpose: data-only RF calibration/configuration catalog for the RTW8852A PHY/RF path logic. The file encodes ordered register/RF write sequences as `static const struct rtw89_reg5_def []`, then publishes each sequence as an `rtw89_rfk_tbl` via `RTW89_DECLARE_RFK_TBL(...)`.

Important symbols/configuration:
- Table families are grouped by calibration flow: `tssi_*`, `rfk_*`, `dack_*`, `dpk_*`, `iqk_*`.
- Per-path mirroring is explicit: path A mostly uses `0x58xx/0x12xx/0x5exx`, path B uses `0x78xx/0x32xx/0x7exx`.
- Band variants are split into dedicated tables such as `*_2g`, `*_5g`, and finer 5 GHz buckets like `*_5g_1`, `*_5g_3`, `*_5g_4`.
- Macro families imply operation type:
  - `RTW89_DECL_RFK_WM(...)`: masked MMIO write.
  - `RTW89_DECL_RFK_WRF(...)`: RF-register write.
  - `RTW89_DECL_RFK_WS(...)` / `WC(...)`: set/clear bits.
  - `RTW89_DECL_RFK_DELAY(...)`: mandatory timing barrier.
- Several tables are clearly phase-based state machines: forward/setup (`*_f_*`, `*_sf_*`, `*_set_*`), mid (`*_m_*`), restore (`*_r_*`, `*_restore_*`).

Dependencies:
- Depends on `rtw8852a_rfk_table.h` for declarations and, transitively, `phy.h` for `struct rtw89_reg5_def`, `struct rtw89_rfk_tbl`, and the `RTW89_DECL_*` / `RTW89_DECLARE_RFK_TBL` macros.
- Consumers are elsewhere in the driver; this file itself contains no execution logic.

Integration role:
- Serves as the hardware-programming payload behind higher-level RFK/TSSI/IQK/DPK routines.
- The split into many small tables suggests callers compose flows conditionally by path, band, DBCC mode, and calibration stage.
- Because tables are exported as named globals, the symbol names themselves are part of the internal integration contract.

Risks:
- Extremely high magic-number density; correctness depends on undocumented register semantics not present here.
- Order matters. Repeated writes to the same register/mask with different values are sequencing, not redundancy; table consumers must not reorder, deduplicate, or merge entries.
- A/B duplication is large and mostly manual, so path drift is easy to introduce.
- Header/C drift is possible because every published table needs a matching extern.
- A visible outlier worth checking: `rtw8852a_tssi_slope_cal_org_defs_b` writes `0x7878`, while nearby entries follow the `0x7828/30/38/40/48/50/58/60` pattern; could be intentional, but it is the kind of copy/edit hazard this file invites.

Study notes:
- Read this as a declarative microprogram for RF bring-up/calibration, not as normal control-flow C.
- The major conceptual clusters are:
  - TSSI bring-up/tracking/power-control tables.
  - DACK/ADDCK/DADC calibration setup-trigger-restore sequences.
  - DPK baseband/AFE setup/restore flows.
  - IQK setup/restore flows for non-DBCC and per-path DBCC modes.
- When tracing behavior, follow table names first, then compare A/B and 2G/5G deltas; those deltas are the main source of hardware policy encoded here.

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
