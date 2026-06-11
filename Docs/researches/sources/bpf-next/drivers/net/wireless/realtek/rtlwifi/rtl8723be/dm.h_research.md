# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/dm.h

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/dm.h`
- Purpose: DM register map, thresholds, enums, and function declarations shared across the BE driver.
- Important symbols: extensive `DM_REG_*` BB/MAC/RF addresses; DIG thresholds (`DM_DIG_FA_TH*`), table sizes, RATR states, TX power tracking constants, ATC thresholds, and `enum pwr_track_control_method`.
- Dependencies: kernel bit macros, rtlwifi structs, and NL80211 mode constants in the `GET_UNDECORATED_AVERAGE_RSSI` macro.
- Integration role: centralizes the numeric contract that `dm.c` uses when sampling counters and tuning PHY/MAC registers.
- Risks/study notes:
  - The `GET_UNDECORATED_AVERAGE_RSSI` macro references field names that do not match the naming style seen in `dm.c`; worth checking against the actual `struct rtl_priv` definition outside this prompt.
  - `ATC_STATUS_OFF` is commented as “enable” and `ATC_STATUS_ON` as “disable”, so the semantic naming is inverted relative to comments/register meaning.
