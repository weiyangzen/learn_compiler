# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/dm.c

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/dm.c`
Purpose: PCIe-variant DM wrapper that initializes common DM state and runs the watchdog policy for dynamic TX power, DIG, false-alarm handling, RSSI reporting, and EDCA turbo.

Important symbols/configuration: `rtl92de_dm_init()` selects `DM_TYPE_BYDRIVER`, seeds DIG bounds, and enables shared features. `rtl92de_dm_watchdog()` is the periodic orchestrator. Local-only logic is mainly `rtl92d_dm_dynamic_txpower()` and `rtl92d_dm_pwdb_monitor()`.

Dependencies/integration: calls many `rtl8192d/dm_common.c` routines and reuses shared constants from `dm_common.h`. H2C RSSI reporting depends on whether RA mask control is by driver or firmware.

Risks/study notes: several shared features are commented out in the watchdog, notably thermal tracking and rate-adaptive mask refresh. Dynamic TX power thresholds differ between 2.4 GHz and 5 GHz and hinge on smoothed PWDB values from RX processing.
