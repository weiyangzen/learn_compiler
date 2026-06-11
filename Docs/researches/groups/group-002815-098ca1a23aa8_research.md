## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ftm-initiator.c`
- Purpose: implements FTM initiator request construction, firmware command version selection, response parsing, optional RTT smoothing, and PASN-secured ranging state for `iwlmvm`.
- Important symbols:
  - State structs: `iwl_mvm_loc_entry` caches LCI/civic report blobs; `iwl_mvm_smooth_entry` tracks per-peer RTT smoothing; `iwl_mvm_ftm_pasn_entry` stores secured-ranging material and packet numbers.
  - Lifecycle: `iwl_mvm_ftm_start()`, `iwl_mvm_ftm_abort()`, `iwl_mvm_ftm_restart()`, `iwl_mvm_ftm_reset()`.
  - Versioned builders: `iwl_mvm_ftm_start_v5/v7/v8/v9/v11/v12/v13/v14` and matching `iwl_mvm_ftm_put_target_*()` encode firmware ABI drift across `TOF_RANGE_REQ_CMD` revisions.
  - Response side: `iwl_mvm_ftm_range_resp()`, `iwl_mvm_ftm_lc_notif()`, `iwl_mvm_ftm_get_range_resp_ver()`, `iwl_mvm_ftm_resp_size_validation()`.
- Configuration and behavior knobs are mostly compile-time/macros from `constants.h`: smoothing enable/alpha/age/thresholds, algorithm choice, dynamic ACK, secure LTF, NDP/LTF limits, non-trigger-based measurement timing. Runtime feature gates use firmware APIs/capabilities such as `IWL_UCODE_TLV_API_FTM_NEW_RANGE_REQ` and command-version lookup.
- Dependencies: strong coupling to cfg80211 PMSR APIs (`cfg80211_pmsr_report()`, `cfg80211_pmsr_complete()`), mac80211 vif/sta/key state, firmware ABI structs from location-related headers, and internal helpers like `iwl_mvm_send_cmd_status()`, `iwl_mvm_get_sync_time()`, `iwl_mvm_phy_band_from_nl80211()`.
- Integration role: this is the bridge between nl80211/cfg80211 peer measurement requests and Intel firmware ranging commands; it also converts firmware notifications back into cfg80211 PMSR results, preserving per-peer burst indices and optional location elements.
- Risks:
  - Heavy version branching means ABI mismatches are easy if new FW versions alter structure semantics without updating all builder/validator paths.
  - `iwl_mvm_ftm_set_sta()` scans active links and conditionally sets PMF; multi-link or unexpected link-state bugs could silently degrade protected ranging.
  - `iwl_mvm_ftm_lc_notif()` appends location entries without visible deduplication; repeated reports for the same BSSID can accumulate until reset.
  - Old/new API response validation is size-exact; truncated or extended firmware payloads are dropped entirely.
- Study notes: follow the request path in order `iwl_mvm_ftm_start()` -> versioned `*_cmd_*`/`*_put_target_*` -> `iwl_mvm_ftm_send_cmd()`, then response flow `iwl_mvm_ftm_range_resp()` -> `iwl_mvm_ftm_get_lci_civic()` / smoothing / cfg80211 report. The code’s core difficulty is firmware-version compatibility, not ranging math.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ftm-responder.c`
- Purpose: configures firmware FTM responder mode, dynamic responder LCI/civic/PASN data, and responder-side PASN station cleanup/statistics.
- Important symbols:
  - `iwl_mvm_ftm_start_responder()` drives responder startup from AP `bss_conf`, validates AP mode, refreshes PHY context, sends static config, then optional dynamic config.
  - `iwl_mvm_ftm_responder_cmd()` builds `TOF_RESPONDER_CONFIG_CMD` with version-dependent bandwidth/NDP/band/BSS color fields.
  - Dynamic config paths: `iwl_mvm_ftm_responder_dyn_cfg_v2()` packs aligned IE payloads; `..._v3()` uses embedded buffers plus optional PASN HLTK data.
  - PASN cleanup: `iwl_mvm_resp_del_pasn_sta()`, `iwl_mvm_ftm_responder_clear()`.
  - Stats intake: `iwl_mvm_ftm_responder_stats()` aggregates FW responder stats into `cfg80211_ftm_responder_stats`.
- Configuration points: channel width mapping varies by command version (`set_bw_v1` vs `set_bw_v2`); NDP parameters are enabled from responder config version 8 upward; version 9 adds non-trigger-based timing/BSS color; dynamic config command version 2 vs 3 materially changes payload layout.
- Dependencies: AP-mode `ieee80211_vif`/`ieee80211_bss_conf`, channel context RCU access, internal station allocation/security helpers, firmware command/version discovery, and cfg80211 responder parameter layout.
- Integration role: responder setup sits between AP beacon/channel context state and firmware ranging responder support. It also keeps driver-owned PASN responder state in sync with FW-owned responder station objects.
- Risks:
  - `iwl_mvm_ftm_start_responder()` assumes AP mode with active `ap_ibss_active`; failure modes return generic `-EIO`/`-EINVAL`, so debugging bad caller state may be noisy.
  - Dynamic config size checks are strict; oversized LCI/civic blobs hard-fail with `-ENOBUFS`.
  - Version fallback only recognizes DYN_CONFIG versions 2 and 3; unknown future versions become unsupported immediately.
- Study notes: the key split is “static responder config” vs “dynamic metadata/key config.” Review `iwl_tof_responder_config_cmd*` and `iwl_tof_responder_dyn_config_cmd*` ABI definitions alongside this file.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/fw-api.h`
- Purpose: umbrella header that pulls together firmware API definition headers used by `mvm`.
- Important symbols/configuration: no logic; it is a curated include list for command/notification ABI groups such as `location.h`, `mac-cfg.h`, `phy.h`, `rx.h`, `scan.h`, `sta.h`, `tx.h`, `rfi.h`.
- Dependencies: every consumer of `fw-api.h` implicitly depends on the transitive ABI surface defined under `fw/api/*`.
- Integration role: centralizes firmware ABI exposure for source files like `mac-ctxt.c`; keeps call sites from manually including many per-group headers.
- Risks: header ordering/transitive dependency changes can create subtle compile breaks; because this is a broad umbrella, edits can expand rebuild scope.
- Study notes: for this work item, `fw/api/location.h` is the relevant downstream dependency for FTM code, and `fw/api/mac-cfg.h` / related headers matter for MAC/link context code.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/fw.c`
- Purpose: major firmware bring-up/orchestration file for MVM: start/init/runtime ucode loading, ALIVE notification handling, RF-kill-safe init, PHY/NVM setup, regulatory/BIOS-derived tables, SAR/PPAG/TAS/LARI/UATS config, and recovery plumbing.
- Important symbols:
  - Boot path: `iwl_mvm_load_ucode_wait_alive()`, `iwl_run_unified_mvm_ucode()`, `iwl_run_init_mvm_ucode()`, `iwl_mvm_load_rt_fw()`, `iwl_mvm_up()`, `iwl_mvm_load_d3_fw()`.
  - Notification handlers: `iwl_alive_fn()`, `iwl_wait_init_complete()`, `iwl_wait_phy_db_entry()`, `iwl_mvm_mfu_assert_dump_notif()`, `iwl_mvm_rx_mfuart_notif()`.
  - Command send helpers: `iwl_send_tx_ant_cfg()`, `iwl_send_rss_cfg_cmd()`, `iwl_send_phy_cfg_cmd()`, `iwl_mvm_send_dqa_cmd()`, `iwl_mvm_send_recovery_cmd()`.
  - Platform-policy init: `iwl_mvm_lari_cfg()`, `iwl_mvm_ppag_init()`, `iwl_mvm_sar_init()`, `iwl_mvm_sar_geo_init()`, `iwl_mvm_tas_init()`, `iwl_mvm_uats_init()`, `iwl_mvm_sgom_init()`.
- Configuration/features are highly firmware- and platform-gated: command versions, API/capability bits, device family checks, BIOS/ACPI/UEFI tables, RF kill state, unified-vs-init firmware model, DQA/new-RX/new-station APIs, and thermal/RFI/PTP/time-sync hooks.
- Dependencies: nearly every core subsystem is touched here: transport, firmware runtime, NVM/PNVM, ACPI/BIOS regulatory tables, paging, PHY DB, scanning, LED sync, SAR/PPAG/TAS policy helpers, MEI, debug TLVs, mac80211/cfg80211.
- Integration role: this is the central “firmware control plane” for MVM. `iwl_mvm_up()` sequences hardware start, firmware boot, queue/config initialization, regulatory power policy, scan configuration, recovery state restore, and optional telemetry hooks.
- Risks:
  - Extensive version/capability branching means platform regressions often come from missed combinations rather than single-path bugs.
  - Error handling is mostly linear but spans many side effects; partial init followed by `iwl_mvm_stop_device()` is the main rollback boundary.
  - Several helpers intentionally treat unsupported/missing BIOS tables as non-fatal, so behavior differences may be silent rather than explicit.
  - `iwl_alive_fn()` and bring-up code interpret multiple notification structure versions; malformed or unexpected packet sizes drop progress.
- Study notes: start with `iwl_mvm_up()` as the top-level runtime path, then drill into `iwl_mvm_load_rt_fw()` and `iwl_mvm_load_ucode_wait_alive()`. Separate “firmware boot sequencing” from “policy table uploads” to keep the file tractable.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/led.c`
- Purpose: small LED control layer exposing an `led_classdev` and mapping brightness changes either to a firmware LED command or direct CSR register writes.
- Important symbols:
  - `iwl_mvm_leds_init()` allocates/registers the LED class device and interprets module parameter `iwlwifi_mod_params.led_mode`.
  - `iwl_mvm_leds_sync()` reapplies LED state after firmware restart for newer device families.
  - `iwl_mvm_leds_exit()` unregisters and frees the LED name.
  - Internal dispatch: `iwl_mvm_led_set()` chooses firmware command vs CSR register; `iwl_mvm_send_led_fw_cmd()` sends `LEDS_CMD` asynchronously.
- Configuration: supported modes are effectively `RF_STATE` or disabled; `IWL_LED_BLINK` is explicitly rejected and downgraded. Firmware capability `IWL_UCODE_TLV_CAPA_LED_CMD_SUPPORT` selects command-based control.
- Dependencies: Linux LED subsystem, firmware-running state, transport register I/O, and mac80211 `wiphy_name()`/radio LED trigger naming.
- Integration role: called during MVM initialization and restart sync; keeps user-visible LED semantics aligned with RF state.
- Risks:
  - Async FW LED command failures are only warned, so LED desync is non-fatal and easy to miss.
  - Older families bypass firmware and write the CSR directly, so behavior differs significantly across hardware generations.
- Study notes: simple file; the most relevant interaction is `iwl_mvm_leds_sync()` being called from firmware bring-up in `fw.c`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/link.c`
- Purpose: manages per-link firmware link contexts for multi-link capable firmware/mac80211 state, including add/modify/remove/disable flows and default link initialization.
- Important symbols:
  - `iwl_mvm_add_link()`, `iwl_mvm_link_changed()`, `iwl_mvm_remove_link()`, `iwl_mvm_disable_link()`.
  - `iwl_mvm_set_link_fw_id()` assigns a default firmware link ID from the MAC ID when unset.
  - `iwl_mvm_link_cmd_send()` is the common `LINK_CONFIG_CMD` sender.
  - `iwl_mvm_init_link()` seeds per-link state such as invalid sta IDs and SMPS requests.
- Configuration and behavior:
  - Command content depends on `LINK_CONFIG_CMD` version (`listen_lmac` omitted from v2+, `flags_mask` omitted from v6+).
  - `iwl_mvm_link_changed()` encodes QoS/basic rates/protection flags/HE/EHT options, BSS color, RU 2 MHz block, nontransmitted BSSID data, CSA TX blocking, and active/inactive transitions.
  - HE/EHT enablement is filtered by module params (`disable_11ax`, `disable_11be`), association state, and PHY-context command version.
- Dependencies: mac80211 `ieee80211_bss_conf`, per-link `iwl_mvm_vif_link_info`, PHY contexts, session protection, SF update, rate/protection/QoS helper functions from MAC-context code, and firmware command/version helpers.
- Integration role: this is the per-link analogue to MAC context management; it translates link-local mac80211 state into `LINK_CONFIG_CMD` for firmware with MLO-era APIs.
- Risks:
  - Driver assumes `link ID == MAC ID` in nearby code paths elsewhere; here `fw_link_id` indirection exists, so mismatches would be subtle.
  - `iwl_mvm_link_changed()` contains many state-dependent branches; invalid `link_info->phy_ctxt` during active transitions is silently tolerated in some cases and fatal in others.
  - Commented assumptions like default beacon interval knowledge or EHT puncturing conditions indicate incomplete FW/driver contract coverage.
- Study notes: compare this file with `mac-ctxt.c`: `mac-ctxt.c` owns whole-interface contexts, while `link.c` handles per-link refinement for newer firmware APIs.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mac-ctxt.c`
- Purpose: manages MAC context allocation and firmware upload for VIFs, beacon template generation, QoS/basic-rate/protection setup, TSF/MAC ID assignment, and several MAC-related firmware notifications.
- Important symbols:
  - Resource assignment: `iwl_mvm_mac_ctxt_init()`, `iwl_mvm_mac_ctxt_recalc_tsf_id()`, iterator helpers for MAC/TSF sharing policy.
  - Context senders: `iwl_mvm_mac_ctxt_add()`, `iwl_mvm_mac_ctxt_changed()`, `iwl_mvm_mac_ctxt_remove()`, with per-type builders for STA/AP/GO/IBSS/monitor/P2P device.
  - Beacon handling: `iwl_mvm_mac_ctxt_beacon_changed()`, `iwl_mvm_mac_ctxt_send_beacon_v6/v7/v9()`, `iwl_mvm_mac_ctxt_set_tim()`, `iwl_mvm_mac_ctxt_set_tx()`.
  - Common parameter helpers: `iwl_mvm_set_fw_basic_rates()`, `iwl_mvm_set_fw_protection_flags()`, `iwl_mvm_set_fw_qos_params()`, `iwl_mvm_set_fw_dtim_tbtt()`.
  - Notifications: `iwl_mvm_rx_beacon_notif()`, missed-beacon handlers, stored-beacon RX reinjection, probe-response data update, channel-switch start/error handling.
- Configuration and behavior:
  - TSF sharing tries to co-locate AP/STA interfaces with compatible beacon intervals to reduce drift.
  - Context layout and flags depend on interface type, firmware capabilities (`NEW_BEACON_TEMPLATE`, CSA/TBTT offload, FILS support, short beacon notif, TWT/11ax), and module params (`disable_11ax`, `disable_11be`).
  - Beacon template ABI is versioned: old v6, CSA-aware v7, newer v9 with FILS/link-id/BTWT offsets.
- Dependencies: tight integration with mac80211 VIF/BSS/link state, firmware MAC/link/beacon command structs, internal station helpers, channel-switch/time-event logic, debug trigger infrastructure, and rate tables from wiphy bands.
- Integration role: this is the main translator between mac80211 virtual interface semantics and firmware MAC-context/beacon programming. It also handles FW-originated MAC events that feed back into mac80211 connection loss, beacon loss, CSA completion, and stored-beacon RX paths.
- Risks:
  - The file mixes old single-link and newer link-aware logic; assumptions like “link ID == MAC ID” appear in notification handling and could become brittle if that invariant changes.
  - Resource assignment failures (`no free ID`, `no free TSF`) are hard failures during interface bring-up.
  - Beacon parsing (`TIM`, CSA/ECSA/TWT IE offsets) assumes well-formed templates; malformed templates degrade features rather than necessarily failing early.
  - Notification parsing is version-sensitive and concurrency-sensitive, using RCU plus mutex assumptions.
- Study notes: read in layers:
  1. `iwl_mvm_mac_ctxt_init()` for ID/TSF policy.
  2. `iwl_mvm_mac_ctx_send()` and per-type builders for upload semantics.
  3. Beacon template senders for transmit-side firmware programming.
  4. RX notification handlers for runtime MAC event feedback.
