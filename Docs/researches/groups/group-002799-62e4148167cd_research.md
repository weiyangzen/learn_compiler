## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/commands.h`
Purpose: protocol/ABI header for `iwlegacy` host<->firmware interaction. It defines command IDs, notification IDs, bitfields, packed wire structs, and layout assumptions for both 3945 and 4965 devices. This is effectively the microcode command surface for RXON, TX, scan, station table, QoS, power, BT coexistence, statistics, calibration, and error reporting.

Important symbols/configuration:
- Command namespace enum: `C_*` host commands and `N_*` firmware notifications such as `C_RXON`, `C_ADD_STA`, `C_SCAN`, `C_TX`, `C_POWER_TBL`, `N_RX`, `N_SCAN_COMPLETE`, `N_COMPRESSED_BA`.
- Sequence helpers: `SEQ_TO_QUEUE`, `SEQ_TO_IDX`, `QUEUE_TO_SEQ`, `SEQ_HUGE_FRAME`, `SEQ_RX_FRAME`; these encode queue/id metadata into `struct il_cmd_header.sequence`.
- Rate/MCS bitfields: `RATE_MCS_*`, antenna masks, HT/CCK/OFDM flags. These govern TX/RX interpretation for `rate_n_flags` across RX results, TX commands, and link quality tables.
- RXON configuration surface: `RXON_FLG_*`, `RXON_FILTER_*`, `struct il_rxon_cmd`, `struct il*_rxon_assoc_cmd`, `struct il_rxon_time_cmd`, channel-switch structs.
- Station/key management: `struct il_addsta_cmd`, `struct il4965_keyinfo`, `STA_FLG_*`, `STA_MODIFY_*`, WEP command structs.
- TX/RX ABI: `struct il_tx_cmd`, `struct il3945_tx_cmd`, `struct il_rx_phy_res`, `struct il4965_tx_resp`, `struct il_rx_pkt`.
- Power/scan/calibration/statistics: `struct il_powertable_cmd`, `struct il_scan_cmd`, `struct il_sensitivity_cmd`, `struct il_calib_diff_gain_cmd`, `struct il_notif_stats`.

Dependencies:
- Pulls in `<linux/ieee80211.h>` for `struct ieee80211_hdr`, `ETH_ALEN`, frame semantics.
- Relies on kernel endianness/types/macros: `__le*`, `cpu_to_le*`, `BIT`, `static_assert`, `offsetof`, `__packed`, `DECLARE_FLEX_ARRAY`, `__struct_group`.
- Cross-file dependency on driver-private types and ops through forward decl `struct il_priv`; actual use is in `.c` files that build/send these layouts.

Integration role:
- Shared contract between `common.c` command queue code and per-chip ops that serialize these structs into DMA-backed command buffers.
- Encodes two device generations in one header: many `3945` vs `4965` struct variants, plus wrapper structs like `il_rxon_cmd` / `il_addsta_cmd`.
- `struct il_rx_pkt` is the generic receive envelope that dispatch code uses to interpret firmware notifications and command completions.

Risks:
- ABI fragility: almost every structure is `__packed`; field order, size, and endianness must match firmware exactly.
- Mixed-generation overlap: wrapper structs are larger/supersets; callers must choose correct wire size when sending.
- Some notifications are variable-layout or partially documented. `struct il3945_rx_frame` is explicitly not safe to dereference directly because offsets depend on PHY stats length.
- Several comments encode behavioral requirements not enforced by types, e.g. RXON clearing station/txpower state, scan timing constraints, LQ table HT-vs-legacy rules.

Study notes:
- Treat this file as the firmware interface reference first and a normal header second.
- Start from `struct il_cmd_header`, `struct il_rx_pkt`, `struct il_tx_cmd`, `struct il_rxon_cmd`, and `struct il_addsta_cmd`; those are the core message families.
- The long comments are operationally important: they explain reset/association/scan/power sequencing that later code assumes rather than revalidates.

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
