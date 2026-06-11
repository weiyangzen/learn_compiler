# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/dm.h

Source group: `group-002863-c2788b5b38cc`
Grouped report: `Docs/researches/groups/group-002863-c2788b5b38cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/dm.h`
- Purpose: register map, thresholds, enums, and external DM entry points for the RTL8188EE dynamic-mechanism subsystem.
- Important symbols/configuration: antenna constants (`MAIN_ANT`, `AUX_ANT`, `*_CG_TRX`, `*_CGCS_RX`), BB/MAC/RF register definitions, DIG thresholds (`DM_DIG_FA_*`), TX power levels (`TXHIGHPWRLEVEL_*`), antenna-diversity enums, and `enum pwr_track_control_method`.
- Dependencies: shared with `dm.c`, `hw.c`, and `phy.c`; register constants are consumed directly by BB/RF programming paths.
- Integration role: serves as the local ABI for DM helpers (`rtl88e_dm_init`, `rtl88e_dm_watchdog`, TX power tracking, antenna callbacks) and centralizes chip-specific tuning constants.
- Risks: dense magic-number header with minimal semantic grouping; duplicated “length” vs “size” table constants invite drift; guard/name comments still reference other chips (`RTL92CE`), so copy/paste heritage is obvious.
- Study notes: use this header as the lookup table when reading `dm.c`; most “why this constant?” questions point back to the threshold macros here.
