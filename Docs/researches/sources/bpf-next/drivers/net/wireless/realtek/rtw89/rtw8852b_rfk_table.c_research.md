# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk_table.c

Source group: `group-002904-cb58faa092bd`
Grouped report: `Docs/researches/groups/group-002904-cb58faa092bd_research.md`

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
