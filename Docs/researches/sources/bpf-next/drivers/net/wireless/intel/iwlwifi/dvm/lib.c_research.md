# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/lib.c

Source group: `group-002802-4dde6172ced6`
Grouped report: `Docs/researches/groups/group-002802-4dde6172ced6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/lib.c`

Purpose: mixed DVM library helpers covering TX power commands, basic temperature handling, IBSS station management, TX FIFO flush, Bluetooth coexistence runtime logic, RX chain selection, WoWLAN programming, and the generic DVM command send wrapper.

Important symbols/configuration:
- TX power: `iwlagn_send_tx_power()` clamps requested user limit against `nvm_data->max_tx_pwr_half_dbm`.
- Temperature: `iwlagn_temperature()` reads stats and hands off to thermal throttle.
- Queue flushing: `iwlagn_txfifo_flush()`, `iwlagn_dev_txfifo_flush()`.
- BT coexistence: lookup tables `iwlagn_def_3w_lookup` / `iwlagn_concurrent_lookup`, config sender `iwlagn_send_advance_bt_config()`, RSSI monitor logic, traffic-change work handler, UART/coex-profile parsing, reduced-TX-power and ACK/CTS kill-mask logic.
- RX chain logic: `iwl_get_active_rx_chain_count`, `iwl_get_idle_rx_chain_count`, `iwlagn_set_rxon_chain()`, `iwl_toggle_tx_ant()`.
- WoWLAN suspend path under `CONFIG_PM_SLEEP`: key material extraction, pattern programming, `iwlagn_suspend()`.
- Command funnel: `iwl_dvm_send_cmd()` / `iwl_dvm_send_cmd_pdu()` enforce RF-kill/CT-kill/FW-error/ucode-loaded checks and mutex rules.

Dependencies:
- Uses `dev.h` state heavily, many firmware structs/constants from `commands.h`/`agn.h`, transport send API, mac80211 station/RSSI/key helpers, and PM/WoWLAN interfaces.
- Several helper calls are external to this file (`iwl_send_prio_tbl`, `iwl_update_tkip_key`, `iwl_set_dynamic_key`, `iwl_tt_handler`, etc.).

Integration role:
- Acts as the operational glue between mac80211 callbacks and firmware.
- `iwl_dvm_send_cmd*()` is the common safe transport wrapper used across the DVM codebase.

Risks:
- BT coexistence code is highly stateful and workqueue-driven; races with scan, association mode, and multi-context behavior are explicitly worked around rather than structurally eliminated.
- WoWLAN key programming temporarily drops the mutex due to lock ordering; correctness relies on suspend-path assumptions.
- `iwlagn_set_rxon_chain()` directly mutates staging RXON based on multiple subsystems (BT, power save, calibration), making regressions easy.

Study notes:
- When debugging BT behavior, trace: notification handler -> workqueue -> chain/SMPS/RSSI adjustments -> `REPLY_BT_CONFIG`.
- The send wrapper is a good place to understand why commands may be rejected before transport submission.
