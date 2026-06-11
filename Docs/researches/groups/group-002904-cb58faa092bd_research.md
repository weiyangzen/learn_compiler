## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk_table.c`
Purpose: pure data file for RTL8852B RFK/RF calibration programming tables. It defines many `static const struct rtw89_reg5_def` arrays and then exposes each as an `rtw89_rfk_tbl` via `RTW89_DECLARE_RFK_TBL(...)`. There is no control flow here; sequencing is encoded in table order.

Important symbols/configuration:
- Macros used as the table DSL: `RTW89_DECL_RFK_WM(...)` for masked register writes, `RTW89_DECL_RFK_WRF(...)` for RF-path writes, `RTW89_DECL_RFK_DELAY(...)` for timing gaps, `RTW89_DECLARE_RFK_TBL(...)` for exported table objects.
- Major table families:
  - `rtw8852b_afe_init_defs`: initial AFE programming for both paths.
  - `check_addc_*`, `check_dadc_en_*`, `check_dadc_dis_*`: ADC/DADC check and enable/disable sequences, split by RF path A/B.
  - `dack_s0_*`, `dack_s1_*`: multi-stage DACK sequences for path 0 and path 1.
  - `dpk_afe_*`, `dpk_kip_defs`: DPK-related AFE setup/restore and KIP setup.
  - `tssi_*`: large set of TSSI system, tx power init, DCK, DAC gain, slope, and alignment presets, often split by path and band (`2g`, `5g1`, `5g2`, `5g3`).
- Heavy use of hard-coded register addresses and masks such as `0x58xx` for path A-looking TX/TSSI blocks and `0x78xx` for path B-looking mirrors.

Dependencies:
- Depends on `rtw8852b_rfk_table.h`, which in turn provides `struct rtw89_reg5_def`, `struct rtw89_rfk_tbl`, RF path enums, and helper macros via `phy.h`.
- Also relies on `BIT(...)` macro and the ABI/layout expectations of the RFK table interpreter elsewhere in the driver.

Integration role:
- Acts as the chip-specific parameter store for RF calibration and TX power/TSSI bring-up.
- The header-exported `_tbl` symbols are intended for reuse by runtime calibration code; this file centralizes the exact register script data so operational logic can stay table-driven.

Risks:
- Extremely order-sensitive: changing entry order, masks, or delays can alter hardware state in ways the compiler cannot validate.
- High duplication between A/B path tables and among 2G/5G variants raises copy/paste risk.
- Magic numbers dominate; intent is largely undocumented.
- A few visible asymmetries merit verification during study, not assumption: `rtw8852b_tssi_dac_gain_defs_a` has an extra `0x58b0` bit-10 write not mirrored in `_b`; `rtw8852b_dpk_afe_defs` writes `0x32a0` with mask `0x000f0000` while restore uses `0x000FF000`.

Study notes:
- Best read as a register-script catalog, not as algorithmic code.
- Group by calibration phase first, then compare A/B and band variants for deltas.
- When tracing behavior, focus on which tables are “setup”, “trigger”, and “restore”; e.g. DACK uses explicit stage 1/2/3 tables and some phases include `RTW89_DECL_RFK_DELAY(1)` barriers.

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
