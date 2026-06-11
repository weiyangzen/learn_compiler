# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_rfk_table.c

Source group: `group-002900-2249e8cca1b6`
Grouped report: `Docs/researches/groups/group-002900-2249e8cca1b6_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_rfk_table.c`
Purpose: this file is a pure RF-calibration data definition unit for the RTW8851B driver. It encodes ordered register/RF write sequences and delays as `static const struct rtw89_reg5_def[]` arrays, then exposes each sequence as an `rtw89_rfk_tbl` via `RTW89_DECLARE_RFK_TBL(...)`.

Important symbols/configuration:
- Table groups map to calibration phases: `dadck_*`, `dack_*`, `iqk_*`, `tssi_*`, and `nctl_post_*`.
- Operation macros visible here:
  - `RTW89_DECL_RFK_WM(...)`: masked write to a baseband/MAC/MMIO-style register.
  - `RTW89_DECL_RFK_WRF(...)`: masked RF-register write; all such writes here target `RF_PATH_A`.
  - `RTW89_DECL_RFK_DELAY(...)`: required timing gaps between writes.
  - `RTW89_DECLARE_RFK_TBL(...)`: emits the exported table object for each array.
- Band/path specialization is explicit in names: `_2g`, `_5g`, `_80`, `_others`, `_a`.
- Several tables are large static parameter blocks rather than procedural logic, especially `rtw8851b_tssi_init_txpwr_defs_a`, `rtw8851b_tssi_dac_gain_defs_a`, and the TSSI slope/alignment tables.

Dependencies:
- Direct include is `rtw8851b_rfk_table.h`.
- Actual type and macro dependencies come transitively from `phy.h`: `struct rtw89_reg5_def`, `struct rtw89_rfk_tbl`, `BIT`, `MASKDWORD`, `RF_PATH_A`, and the RFK declaration macros.

Integration role:
- This file is a hardware-programming catalog for other RFK code to consume; it contains no control flow itself.
- The driver can select one of these prebuilt tables based on calibration phase, band, and mode, then replay the sequence through a common RFK executor.
- The split into many narrowly named tables suggests reuse across distinct calibration entry points and post-processing steps.

Risks:
- Heavy use of magic addresses, masks, and literal values makes review difficult and raises regression risk if any field definition changes.
- Ordering is semantically critical; many sequences toggle bits, insert short delays, then restore state. Reordering or deduplicating writes would be unsafe.
- `_2g`/`_5g` and `_80`/`_others` tables are close variants; divergence bugs are easy to introduce.
- `rtw8851b_tssi_dac_gain_defs_a` zeroes a long contiguous range of registers one by one; omissions or offset mistakes would be hard to spot in review.
- Because these are compile-time constants, there is no local validation of register compatibility, timing constraints, or table completeness.

Study notes:
- Read this file as declarative firmware-style scripting, not as algorithmic C.
- Group related tables when studying: DADCK/DACK setup and teardown, IQK clock/TXK/MAC-BB transitions, then TSSI system/init/slope/track blocks.
- The most informative names for understanding flow are the exported table names rather than the individual register literals.
