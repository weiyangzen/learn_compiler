# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/dm.h

Source group: `group-002876-084c6f60f2c7`
Grouped report: `Docs/researches/groups/group-002876-084c6f60f2c7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/dm.h`
This header is the DM register/tuning contract: register addresses, thresholds, enum values, and exported entry points for the dynamic-mechanism code in `dm.c`.

Important symbols/configuration:
- Antenna-selection constants: `MAIN_ANT`, `AUX_ANT`, and CG/TRX or CGCS mappings.
- Register map aliases such as `DM_REG_CCK_CCA_11AC`, `DM_REG_IGI_A_11AC`, `DM_REG_EDCA_BE_11N`.
- DIG/false-alarm thresholds: `DM_DIG_FA_TH0/TH1/TH2`, `DM_DIG_FA_UPPER/LOWER`.
- Rate-adaptation states: `DM_RATR_STA_INIT/HIGH/MIDDLE/LOW`.
- Thermal/power tracking limits: `TXSCALE_TABLE_SIZE`, `TXPWRTRACK_MAX_IDX`, `AVG_THERMAL_NUM_8812A`, `TXPWR_TRACK_TABLE_SIZE`, `MAX_PATH_NUM_8812A`, `MAX_PATH_NUM_8821A`.
- ATC/CFO tuning: `ATC_STATUS_*`, `CFO_THRESHOLD_XTAL`, `CFO_THRESHOLD_ATC`.
- `enum pwr_track_control_method` drives the BBSWING/TXAGC/MIX_MODE behavior used in `dm.c`.

Dependencies:
- Relies on common bit helpers/macros (`BIT`, `BIT_OFFSET_LEN_MASK_32`) and mac80211 interface-mode values referenced by `GET_UNDECORATED_AVERAGE_RSSI`.
- Exported prototypes tie directly into PHY/FW/runtime code paths elsewhere.

Integration role:
- Serves as the ABI between the driver core and the DM implementation.
- Encodes chip-specific numeric policy in preprocessor form, so callers do not need to duplicate register/threshold knowledge.

Risks:
- The header mixes 11N/11AC naming and 8812/8821-specific constants in one namespace, which increases misuse risk.
- Many register constants are raw literals; incorrect reuse across chips/bands would be hard to detect at compile time.
- The macro-heavy style hides types and side effects.

Study notes:
- Use this header as the legend for `dm.c`: most “magic values” there map back to names here.
- Distinguish carefully between path-count constants for 8812 (`2`) and 8821 (`1`).
