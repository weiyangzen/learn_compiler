# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/debugfs.c

Source group: `group-002801-859f9dc788a3`
Grouped report: `Docs/researches/groups/group-002801-859f9dc788a3_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/debugfs.c`
- Purpose: exposes DVM internal state, firmware telemetry, knobs, and test hooks through Linux `debugfs`.
- Important symbols/configuration: macro families `DEBUGFS_ADD_FILE`, `DEBUGFS_*_FILE_OPS` reduce repetitive file-op declarations. Read/write handlers cover SRAM/NVM dumps, station tables, channel lists, status bits, RX handler counters, QoS state, thermal throttling, HT40 toggle, temperature, power-save command/override, uCode RX/TX/general/BT stats, sensitivity and chain-noise state, missed-beacon and PLCP thresholds, RF reset, TX FIFO flush, BT traffic, protection mode, echo test, calibration-disable mask, firmware restart, and optional event-log dump.
- Dependencies: uses debugfs and kernel helpers plus local driver APIs from `iwl-debug.h`, `iwl-trans.h`, `iwl-io.h`, `dev.h`, and `agn.h`; relies on many `struct iwl_priv` internals and `commands.h`-defined statistics/calibration structs indirectly through those headers.
- Integration role: operational observability/control surface for developers. It reads the same statistics and calibration state maintained by the runtime code, can trigger some firmware/driver actions (`iwl_send_statistics_request`, `iwl_force_rf_reset`, `iwlagn_dev_txfifo_flush`, `iwl_dvm_send_cmd_pdu`), and registers the whole hierarchy in `iwl_dbgfs_register()`.
- Risks: many handlers trust internal state sizes and snapshot consistency; several buffers are manually sized and formatted, so truncation is possible though `scnprintf` limits overflow; write handlers let users perturb runtime behavior significantly, including disabling calibrations or forcing firmware error paths; locking discipline varies by datum, with some values read lockless and others under `spin_lock_bh` or `mutex`.
- Study notes: the most relevant pieces for understanding calibration are `sensitivity`, `chain_noise`, `ucode_*_stats`, `missed_beacon`, `plcp_delta`, and `calib_disabled`. `iwl_dbgfs_register()` is also useful as an inventory of what the driver authors considered debuggable and mutable at runtime.
