# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/common.c

Source group: `group-002799-62e4148167cd`
Grouped report: `Docs/researches/groups/group-002799-62e4148167cd_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/common.c`
Purpose: shared implementation for Intel `iwlegacy` 3945/4965 devices. It centralizes register access, EEPROM/regulatory parsing, host-command queueing, scan lifecycle, station-table management, RXON/power/QoS/BT config, TX/RX queue management, mac80211 callbacks, watchdog/reset handling, and low-level APM bring-up/stop.

Important symbols/configuration:
- Register/NIC access helpers: `_il_poll_bit`, `il_poll_bit`, `_il_grab_nic_access`, `il_rd_prph`, `il_wr_prph`, `il_read_targ_mem`, `il_write_targ_mem`.
- Host command path: `il_send_cmd_sync`, `il_send_cmd_async`, `il_enqueue_hcmd`, `il_tx_cmd_complete`, `il_get_cmd_string`; these use `struct il_host_cmd`, `struct il_device_cmd`, `struct il_rx_pkt`, and command queue metadata.
- Module params: `led_mode` and `bt_coex_active`; both alter runtime behavior without code changes.
- EEPROM/regulatory setup: `il_eeprom_init`, `il_init_channel_map`, `il_init_geos`, plus EEPROM band tables (`il_eeprom_band_1`..`7`).
- Power/scan control: `il_build_powertable_cmd`, `il_power_update_mode`, `il_scan_cancel_timeout`, `il_mac_hw_scan`, dwell-time helpers.
- Station handling: `il_prep_station`, `il_send_add_sta`, `il_add_station_common`, `il_remove_station`, `il_restore_stations`, `il_send_lq_cmd`.
- RXON/association helpers: `il_send_rxon_timing`, `il_check_rxon_cmd`, `il_full_rxon_required`, `il_set_rxon_channel`, `il_set_rxon_ht`, `il_connection_init_rx_config`.
- Queue/DMA management: `il_rx_queue_alloc`, `il_rx_queue_update_write_ptr`, `il_tx_queue_init`, `il_tx_queue_free`, `il_cmd_queue_free`, `il_queue_space`.
- mac80211 integration: `il_mac_config`, `il_mac_bss_info_changed`, `il_mac_add_interface`, `il_mac_remove_interface`, `il_mac_change_interface`, `il_mac_conf_tx`, `il_mac_flush`, `il_mac_reset_tsf`.
- Reset/error flow: `il_irq_handle_error`, `il_force_reset`, `il_bg_watchdog`, `il_apm_init`, `il_apm_stop`.

Dependencies:
- Linux core, PCI, DMA, locking, timers, workqueues, LED class, and `mac80211`.
- Heavy dependence on `common.h` for private structs, inline MMIO helpers, state bits (`S_*`), queue helpers, and per-device ops (`il->ops`).
- Many behaviors are delegated through ops hooks: `send_led_cmd`, `request_scan`, `update_chain_flags`, `send_tx_power`, `build_addsta_hcmd`, `post_associate`, `config_ap`, `manage_ibss_station`, `txq_init`, `txq_attach_buf_to_tfd`, `dump_nic_error_log`, etc.

Integration role:
- This is the shared core around which chip-specific code plugs in through `il->ops` and config tables in `il->cfg`.
- It translates mac80211 events and kernel policy into firmware commands defined in `commands.h`.
- It maintains multiple state machines simultaneously: firmware readiness, scanning, command queue in-flight state, station presence in driver vs firmware, power-save mode, HT mode, and channel/rxon staging vs active state.

Risks:
- Concurrency complexity is high: `mutex`, `reg_lock`, `sta_lock`, `hcmd_lock`, queue locks, workqueues, timers, and tasklets all interact. Several functions require exact lock context (`lockdep_assert_held`).
- Many operations are deferred under scan or power-save and later replayed (`sleep_cmd_next`, `tx_power_next`, `scan_completed` work). State skew is possible if callers assume immediate hardware application.
- Firmware ABI coupling is tight; `il_enqueue_hcmd()` must pick correct command size, huge-buffer mode, DMA mapping, and sequence bits.
- Error recovery is aggressive: stuck queues, command queue overflow, NIC-access timeout, and firmware error all schedule restart/reset paths.
- Regulatory/channel data comes straight from EEPROM-derived layouts; mistakes here affect allowed channels, HT40 capability, and TX limits.

Study notes:
- Read this file in subsystems rather than top-to-bottom: command transport, EEPROM/regulatory, power/scan, station/LQ, RXON/mac80211, DMA queues, reset/watchdog.
- The most central abstractions are `il->status` bits, `il->ops`, `il->cfg`, `il->staging` vs `il->active` RXON, and the command queue in `il->txq[il->cmd_queue]`.
- Good pairing with `commands.h`: nearly every major path here eventually materializes one of those packed firmware structs and sends it through `il_send_cmd*()`.
