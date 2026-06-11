# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/phy.h

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/phy.h`
Purpose: declarations and constants for PHY/RF control.

Important symbols/configuration:
- Limits and dimensions: `MAX_PRECMD_CNT`, `MAX_RFDEPENDCMD_CNT`, `MAX_DOZE_WAITING_TIMES_9x`, `MAX_TXPWR_IDX_NMODE_92S`, `RF6052_MAX_PATH`.
- Calibration constants: `IQK_*`, `MAX_TOLERANCE`, `APK_*`.
- EEPROM/thermal/channel-plan offset constants grouped as `CT_OFFSET_*`.
- Data structures: `struct efuse_contents`, `struct tx_power_struct`, antenna selection bitfields.
- Function prototypes for RF/BB/MAC config, tx power, scan backup, bandwidth/channel switch, calibration, IO commands, RF power state.

Dependencies:
- Uses shared enums like `enum radio_path`, `enum io_type`, `enum rf_pwrstate`.

Integration role:
- Defines the internal state layout expected by `phy.c`/`rf.c` and table loading logic.

Risks:
- Duplicate macro definitions (`IQK_ADDA_REG_NUM`, `IQK_DELAY_TIME`) indicate copy/paste drift.
- Prototype typo `rtl92c_phy_config_rf_with_feaderfile` mismatches implementation name; likely unused but worth noting.
- Header guard uses `RTL92C` naming, another lineage artifact.

Study notes:
- Best used as a glossary for PHY constants before reading `phy.c`/`rf.c`.
