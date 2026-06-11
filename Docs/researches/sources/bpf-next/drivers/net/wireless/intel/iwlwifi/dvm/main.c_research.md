# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/main.c

Source group: `group-002802-4dde6172ced6`
Grouped report: `Docs/researches/groups/group-002802-4dde6172ced6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/main.c`

Purpose: op-mode entrypoint and lifecycle manager for DVM: startup/shutdown, workqueue/timer setup, context initialization, ALIVE processing, beacon/BT/statistics/event-log handling, restart/error recovery, queue flow control, and module registration.

Important symbols/configuration:
- Host-command name table `iwl_dvm_cmd_names[]` and command-group registration `iwl_dvm_groups[]`.
- Core runtime helpers: `iwl_update_chain_flags()`, `iwlagn_send_beacon_cmd()`, `iwl_send_statistics_request()`, event tracing/dumping functions, `iwlagn_fw_error()`.
- Work/timer callbacks: beacon update, BT runtime/full concurrency, statistics periodic, ucode trace, tx flush, restart.
- Context setup: `iwl_init_context()` initializes BSS/PAN RXON contexts, command IDs, device types, queue/fifo maps, and mode constraints.
- Thermal config sender: `iwl_rf_kill_ct_config()`.
- ALIVE handling: `iwl_alive_start()` sets runtime-ready state, programs BT/calibration/Tx antennas/RXON/power mode.
- Teardown/restart helpers: `iwl_clear_driver_stations()`, `iwl_down()`, `iwlagn_prepare_restart()`.
- Op-mode start/stop: `iwl_op_mode_dvm_start()`, `iwl_op_mode_dvm_stop()`.
- Error/logging paths: `iwl_nic_error()`, `iwlagn_sw_reset()`, `iwl_dump_nic_error_log()`, `iwl_dump_nic_event_log()`.
- Transport queue hooks and RF-kill: `iwl_stop_sw_queue()`, `iwl_wake_sw_queue()`, `iwl_set_hw_rfkill_state()`.
- Module init/exit: registers rate control and op-mode.

Dependencies:
- Pulls together transport, NVM parsing, mac80211 registration, scan/power/thermal/BT modules, firmware metadata, and debugfs.
- Relies on externally defined helpers like `iwl_run_init_ucode`, `iwl_load_ucode_wait_alive`, `iwlagn_commit_rxon`, `iwl_setup_rx_handlers`, `iwl_tt_initialize`, etc.

Integration role:
- This is the top-level coordinator for the DVM op-mode. It selects `priv->lib` from `device_family`, reads/parses NVM, initializes internal state, registers with transport/mac80211, and handles recovery.
- Connects transport-layer callbacks (`iwl_op_mode_ops`) to DVM internals.

Risks:
- Startup ordering is delicate: transport start, EEPROM read, stop, parse, init, workqueue setup, context init, HW registration.
- Restart/error handling preserves some BT state across `iwl_down()` while clearing most other state; omissions here can create heisenbugs.
- Event-log parsing reads live firmware memory and works around firmware races; debugging output may itself reflect inconsistent snapshots.

Study notes:
- Best file for understanding full DVM lifecycle and subsystem boundaries.
- If tracing a crash/restart, focus on `iwl_nic_error()` -> `iwlagn_sw_reset()` -> `iwlagn_fw_error()` -> `restart` work -> `iwlagn_prepare_restart()`.
