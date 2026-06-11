## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/cfg80211.c`
- Purpose: main `cfg80211` bridge for `mwifiex`; exposes Linux wireless operations for STA/AP/P2P/IBSS, regulatory handling, scan/association/auth, key management, WoWLAN/coalesce, TDLS, radar/CAC, and virtual interface lifecycle.
- Important symbols/config:
  - `reg_alpha2` module param influences initial regulatory hinting.
  - Interface-combination descriptors: `mwifiex_iface_comb_ap_sta`, `_vht`, `_drcs`.
  - Static advertised capabilities: `mwifiex_rates`, 2.4/5 GHz channel tables, `mwifiex_cipher_suites`, `mwifiex_mgmt_stypes`, WoWLAN/coalesce support structs.
  - Core entrypoints: `mwifiex_cfg80211_ops`, `mwifiex_register_cfg80211()`, `mwifiex_add_virtual_intf()`, `mwifiex_del_virtual_intf()`.
- Dependencies visible here: heavy reliance on firmware command helpers and driver state from `main.h`, plus 11n/WMM helpers from `11n.h` and `wmm.h`; many paths issue `mwifiex_send_cmd()` synchronously from cfg80211 callbacks.
- Integration role:
  - Converts nl80211/cfg80211 requests into firmware commands or local state transitions.
  - Owns capability advertisement to mac80211/cfg80211 (`wiphy` bands, flags, features, iface combinations, mgmt stypes, coalesce/WoWLAN support).
  - Bridges host-MLME mode by swapping `.connect/.disconnect` for `.auth/.assoc/.deauth/.disassoc` in `mwifiex_register_cfg80211()`.
- Risks:
  - Large amount of mutable per-interface state (`scan_request`, `roc_cfg`, `auth_flag`, `host_mlme_reg`, `mgmt_frame_mask`, `sched_scanning`) with mixed locking; transition bugs are plausible.
  - Many paths return generic `-1`/`-EFAULT`; error provenance is often lost.
  - Virtual interface type changes reinitialize private state and workqueues; failures mid-transition can leave partial state.
  - Scan/IE handling copies variable IEs into fixed VSIE slots; correctness depends on external limits and slot availability.
  - Regulatory/AP DFS flows are stateful across delayed work (`dfs_cac_work`, `dfs_chan_sw_work`) and beacon IE replacement.
- Study notes:
  - Good reading path: `mwifiex_register_cfg80211()` -> `mwifiex_cfg80211_ops` -> specific flows (`scan`, `connect`/`authenticate`, `start_ap`, `change_virtual_intf`).
  - Watch the separation between station-style connect (`mwifiex_cfg80211_connect`) and host-MLME auth/assoc (`mwifiex_cfg80211_authenticate` / `associate`).
  - `mwifiex_parse_htinfo()` plus station dump helpers show how firmware rate metadata is translated into cfg80211 `rate_info`.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/cfg80211.h`
- Purpose: minimal public header for the cfg80211 integration unit.
- Important symbols/config:
  - Includes `<net/cfg80211.h>` and `main.h`.
  - Declares `int mwifiex_register_cfg80211(struct mwifiex_adapter *);`
- Dependencies: acts as the bridge header between generic driver code and the cfg80211 registration logic in `cfg80211.c`.
- Integration role: provides the only visible exported declaration in this subset for bringing up the `wiphy`/cfg80211 layer.
- Risks: thin header, but tight coupling to `struct mwifiex_adapter` from `main.h`.
- Study notes: this file is intentionally small; most real API surface is implicit via callbacks registered in `cfg80211.c`.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/cfp.c`
- Purpose: channel/frequency/power/rate utility layer; contains regulatory region mapping, static supported-rate tables, and data-rate conversion helpers.
- Important symbols/config:
  - Hardcoded power defaults (`MWIFIEX_TX_PWR_*`), legacy/ad-hoc/supported rate arrays, HT/VHT MCS rate tables, `region_code_mapping_t`.
  - Key helpers: `mwifiex_11d_code_2_region()`, `mwifiex_index_to_data_rate()`, `mwifiex_index_to_acs_data_rate()`, `mwifiex_get_cfp()`, `mwifiex_get_supported_rates()`, `mwifiex_get_rates_from_cfg80211()`.
- Dependencies visible here:
  - Pulls cfg80211 band/channel data from `priv->wdev.wiphy`.
  - Consumes adapter capability flags such as `is_hw_11ac_capable`, `user_dev_mcs_support`, `config_bands`, `fw_bands`, `adhoc_start_band`.
- Integration role:
  - Supplies rate and band translation used by scan, association, and stats/reporting code.
  - Converts region codes from firmware/HW spec into alpha2-like strings for regulatory use.
  - `mwifiex_get_cfp()` ties firmware-facing channel/power tuples back to cfg80211 channel tables.
- Risks:
  - Extensive hardcoded rate/band tables; correctness depends on matching firmware semantics exactly.
  - Many fallbacks silently coerce to rate index 0/default values.
  - `mwifiex_get_supported_rates()` relies on exhaustive `config_bands` switch coverage; unseen combinations may degrade to missing rates.
- Study notes:
  - Read alongside `cfg80211.c` channel/rate advertisement and `cmdevt.c` HW-spec parsing.
  - `ht_info` bit interpretations differ between 11ac and non-11ac helpers; keep the two decoding paths separate.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/cmdevt.c`
- Purpose: command/event transport core between driver and firmware; manages command buffers, pending/current command state, firmware downloads, responses, timeout recovery, and some power-sleep transitions.
- Important symbols/config:
  - Command-node lifecycle: `mwifiex_init_cmd_node()`, `mwifiex_get_cmd_node()`, `mwifiex_clean_cmd_node()`, `mwifiex_insert_cmd_to_free_q()`, `mwifiex_recycle_cmd_node()`.
  - Main pipeline: `mwifiex_send_cmd()` -> `mwifiex_insert_cmd_to_pending_q()` -> `mwifiex_exec_next_cmd()` -> `mwifiex_dnld_cmd_to_fw()` -> `mwifiex_process_cmdresp()`.
  - Event/power flows: `mwifiex_process_event()`, `mwifiex_cmd_timeout_func()`, `mwifiex_check_ps_cond()`, `mwifiex_hs_activated_event()`, `mwifiex_process_hs_config()`, `mwifiex_process_sleep_confirm_resp()`.
  - Firmware-capability parsing: `mwifiex_ret_get_hw_spec()`.
- Dependencies visible here:
  - Uses interface ops callbacks (`host_to_card`, `cmdrsp_complete`, `event_complete`, `card_reset`, `device_dump`, `wakeup`, `update_mp_end_port`) supplied by lower bus layers.
  - Delegates command preparation/response handling to `mwifiex_sta_prepare_cmd()`, `mwifiex_uap_prepare_cmd()`, `mwifiex_process_sta_cmdresp()`, `mwifiex_process_sta_event()`, `mwifiex_process_uap_event()`.
- Integration role:
  - This is the execution spine underneath cfg80211, debugfs, ethtool, and power-management code.
  - `mwifiex_ret_get_hw_spec()` populates foundational adapter capability state later consumed by `cfg80211_register_cfg80211()`.
- Risks:
  - High concurrency sensitivity around `curr_cmd`, pending queues, timers, and wait-queue completion.
  - Timeout recovery is aggressive (`device_dump`, optional `card_reset`) and marks firmware bad globally.
  - `mwifiex_cancel_pending_ioctl()` explicitly notes that nulling `curr_cmd` is dangerous; this is a maintenance hotspot.
  - USB vs non-USB transport header handling diverges in multiple places.
- Study notes:
  - Best tracing path: synchronous `mwifiex_send_cmd(..., sync=true)` to see wait-queue behavior.
  - `mwifiex_ret_get_hw_spec()` is the key capability bootstrap point: band support, 11n/11ac, antenna count, region, API versions, host MLME enablement.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/debugfs.c`
- Purpose: debugfs control/inspection surface for runtime driver state, firmware stats, low-level register/memory/EEPROM access, host-sleep config, coexistence toggles, histogram data, and forced reset.
- Important symbols/config:
  - Top-level debugfs root `mwifiex_dfs_dir`.
  - Per-file handlers for `info`, `debug`, `getlog`, `histogram`, `regrdwr`, `memrw`, `rdeeprom`, `hscfg`, `debug_mask`, `timeshare_coex`, `reset`, `verext`.
  - Macros generate `file_operations`: `MWIFIEX_DFS_ADD_FILE`, `MWIFIEX_DFS_FILE_*_OPS`.
- Dependencies visible here:
  - Mostly thin wrappers around driver service routines like `mwifiex_get_bss_info()`, `mwifiex_get_stats_info()`, `mwifiex_get_debug_info()`, `mwifiex_send_cmd()`, `mwifiex_set_hs_params()`, `mwifiex_cancel_hs()`, `mwifiex_enable_hs()`.
  - `cfg80211.c` invokes `mwifiex_dev_debugfs_init/remove()` during virtual interface add/remove under `CONFIG_DEBUG_FS`.
- Integration role:
  - Operational introspection and manual control plane for developers/operators.
  - Exposes internal firmware/driver knobs that are not part of cfg80211/ethtool ABI.
- Risks:
  - Powerful low-level mutation paths (`memrw`, `regrdwr`, `reset`) can destabilize hardware/firmware.
  - Several commands use static globals (`saved_reg_*`, `saved_offset`, `saved_bytes`, shared `info`) across all devices/interfaces; this is cross-instance state, not per-file or per-netdev.
  - User input validation is minimal and mostly syntax-level.
- Study notes:
  - `info` and `debug` are the safest first reads for understanding runtime state.
  - `timeshare_coex` is gated on `fw_api_ver == MWIFIEX_FW_V15`, showing version-specific feature exposure.
  - Histogram output documents the driver’s rx-rate index encoding, which complements `cfp.c` rate tables.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/decl.h`
- Purpose: shared internal declarations for the driver subset; defines constants, enums, packed protocol-facing structs, and common small helper data structures.
- Important symbols/config:
  - Core limits/sizes: `MWIFIEX_MAX_BSS_NUM`, `MWIFIEX_MIN_DATA_HEADER_LEN`, management/auth header length macros, rate index constants, RX/TX buffer limits.
  - State bits/enums: `mwifiex_bss_type`, `mwifiex_bss_role`, `mwifiex_tdls_status`, `mwifiex_data_frame_type`, `mwifiex_chan_width`, `mwifiex_chan_offset`.
  - Common structs: `mwifiex_wait_queue`, `mwifiex_rxinfo`, `mwifiex_txinfo`, `mwifiex_chan_stats`, `mwifiex_histogram_data`, `mwifiex_iface_comb`, `mwifiex_radar_params`, `mwifiex_11h_intf_state`.
- Dependencies: includes Linux wait/timer/802.11/cfg80211 headers and is consumed broadly by the other files in this subset.
- Integration role:
  - Acts as the internal ABI contract between cfg80211 logic, firmware command/event code, debugfs, and rate/channel utilities.
  - Header-size macros here directly shape skb layout in `cfg80211.c` and command/data framing elsewhere.
- Risks:
  - Packed structs and header-size macros must stay consistent with firmware expectations; silent breakage is possible if changed casually.
  - Several constants are protocol-semantic, not just local tuning values.
- Study notes:
  - This is the best map for decoding field names and magic constants seen elsewhere.
  - `HOST_MLME_*`, `MWIFIEX_MGMT_*`, TDLS, and radar-related definitions are especially relevant to `cfg80211.c`.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/ethtool.c`
- Purpose: minimal ethtool WoL interface for the driver.
- Important symbols/config:
  - `mwifiex_ethtool_get_wol()` maps adapter host-sleep condition bits to `WAKE_*`.
  - `mwifiex_ethtool_set_wol()` converts `ethtool_wolinfo.wolopts` back into `adapter->hs_cfg.conditions`.
  - Exported ops table: `mwifiex_ethtool_ops`.
- Dependencies visible here: depends on `main.h` for `mwifiex_private`, `hs_cfg`, and `HS_CFG_COND_*` constants.
- Integration role:
  - Provides standard netdevice ethtool hook used in `cfg80211.c` when creating virtual netdevices (`dev->ethtool_ops = &mwifiex_ethtool_ops`).
  - Only stages WoL policy in driver state; actual firmware programming occurs through other host-sleep paths.
- Risks:
  - `set_wol` validates only supported option bits and does not itself push configuration to firmware, so persistence/effect timing depends on later host-sleep flows.
  - `WAKE_PHY` is reused for `HS_CFG_COND_MAC_EVENT`, which is semantically broader than strict PHY wake.
- Study notes:
  - Small but useful for understanding how user-space WoL settings feed into the broader host-sleep machinery in `cmdevt.c` and `debugfs.c`.
