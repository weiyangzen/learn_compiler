# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_main.c

Source group: `group-002762-2abde67ff459`
Grouped report: `Docs/researches/groups/group-002762-2abde67ff459_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_main.c`
Purpose: main mac80211 operations for the HTC driver. It handles start/stop, interface and station lifecycle, channel changes, power-save coordination, ANI scheduling, bitrate/rate-control synchronization, and BSS/beacon state changes.

- Important symbols/config:
  - Power helpers: `ath9k_htc_setpower()`, `ath9k_htc_ps_wakeup()`, `ath9k_htc_ps_restore()`, `ath9k_ps_work()`.
  - Reset/channel logic: `ath9k_htc_reset()` and `ath9k_htc_set_channel()` stop RX/TX paths, reset hardware via `ath9k_hw_reset()`, restart WMI receive, set firmware PHY mode, and reconfigure VIF/beacon state.
  - Interface/station provisioning: `ath9k_htc_add_interface()`, `ath9k_htc_remove_interface()`, `ath9k_htc_add_station()`, `ath9k_htc_remove_station()`, monitor-mode special cases.
  - Rate sync to firmware: `ath9k_htc_setup_rate()`, `ath9k_htc_send_rate_cmd()`, `ath9k_htc_update_rate()`, `ath9k_htc_sta_rc_update_work()`.
  - Exported ops table: `struct ieee80211_ops ath9k_htc_ops`.

- Dependencies/integration:
  - Uses WMI command macros heavily (`WMI_CMD`, `WMI_CMD_BUF`) to mirror mac80211 state into firmware.
  - Relies on `htc_drv_txrx.c` for queue drain and aggregation state interaction.
  - Uses many `hw.c` services: reset, TSF, opmode, slottime/global settings, RX filter, ANI/calibration, power modes.
  - Beacon/rfkill/BT coexistence/debug helpers are referenced but defined elsewhere in the ath9k tree.

- Behavioral role:
  - Serves as the policy layer translating mac80211 abstractions into firmware-visible VIF/node/rate/aggregation objects.
  - Maintains counters/bitmaps such as `vif_slot`, `sta_slot`, `num_*_vif`, `num_sta_assoc_vif`, and uses them to derive opmode, BSSID mask, ANI behavior, and monitor constraints.
  - Handles scanning transitions by setting `ATH_OP_SCANNING`, stopping ANI, and later reconfiguring VIF state.

- Risks/study notes:
  - Monitor mode is firmware-constrained to a single special interface, so null-`vif` transmit paths depend on `priv->ah->is_monitoring`.
  - Many operations assume strict pairing of `ps_wakeup()`/`ps_restore()` around firmware/hardware access; mispairing would corrupt `ps_usecount`.
  - Aggregation state is split between firmware commands and host-side `tid_state[]`; inspect together with TX completion logic in `htc_drv_txrx.c`.
  - Interface removal updates BSSID mask after deleting the VIF; this is correct but worth tracing because the mask is derived from remaining active interfaces.
