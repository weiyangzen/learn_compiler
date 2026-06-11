## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mlo.c`
- Purpose: implements EMLSR/MLO policy for Intel `iwlwifi` MLD stations: block/unblock state, forced exits, retry/selection logic, throughput/channel-load/BT/NAN/non-BSS gating, and firmware notification handling.
- Important symbols/configuration: `HANDLE_EMLSR_BLOCKED_REASONS`/`HANDLE_EMLSR_EXIT_REASONS` keep enum-to-string/debug output in sync; timeouts such as `IWL_MLD_PREVENT_EMLSR_TIMEOUT`, `IWL_MLD_EMLSR_PREVENT_SHORT/LONG`, `IWL_MLD_EMLSR_BLOCKED_TMP_NON_BSS_TIMEOUT`; thresholds such as `EMLSR_SEC_LINK_MIN_PERC`, `EMLSR_MIN_TX/RX`, `SCALE_FACTOR` for grading.
- Core control flow: `_iwl_mld_exit_emlsr()` collapses active links to one link via `ieee80211_set_active_links{,_async}()` and records prevention state; `_iwl_mld_emlsr_block()` and `iwl_mld_unblock_emlsr()` manipulate `mld_vif->emlsr.blocked_reasons`; `iwl_mld_retry_emlsr()` restarts internal MLO scan when conditions improve.
- Link selection: `_iwl_mld_select_links()` builds `iwl_mld_link_sel_data`, grades links via `iwl_mld_get_link_grade()`, rejects invalid EMLSR pairs with `iwl_mld_emlsr_pair_state()`, and prefers 2-link EMLSR combinations when their computed grade beats single-link operation.
- Dependencies/integration: tightly coupled to mac80211 (`ieee80211_iterate_active_interfaces_mtx`, link-conf dereferences, connection loss/cfg changes), PHY state (`avg_channel_load_not_by_us` from `phy.c`), firmware ESR notifications, and driver-private `iwl_mld_vif/link/sta` state.
- Risks/study notes: many decisions depend on asynchronous delayed work and bitmask state; repeated exits extend prevention windows, so race analysis around `blocked_reasons` and link activation is important. `reason & IWL_MLD_PREVENT_EMLSR_REASONS` assumes enum values are bitmasks. Channel-load data is explicitly invalid while in EMLSR and must be reset on exit.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mlo.h`
- Purpose: public MLO/EMLSR header exposing policy entry points and small inline helpers used across the MLD subsystem.
- Important helpers: `iwl_mld_emlsr_active()` uses `IEEE80211_VIF_EML_ACTIVE` as the active-state proxy; `iwl_mld_vif_has_emlsr_cap()` gates EMLSR on authorization, station+MLD mode, firmware-advertised capability, and non-CDB hardware.
- Link helpers: `iwl_mld_max_active_links()` selects firmware limits by interface type; `iwl_mld_count_active_links()` counts active chanctx attachments; `iwl_mld_get_primary_link()` resolves primary link, preferring `mld_vif->emlsr.primary` while active; `iwl_mld_get_other_link()` assumes at most two active links.
- Exported integration points: block/unblock/exit APIs, notification handlers, throughput/BT/channel-load checks, NAN/non-BSS block checks, temporary non-BSS blocking, and TPT ignore toggles.
- Test surface: `iwl_mld_emlsr_pair_state()` is exposed only when `CONFIG_IWLWIFI_KUNIT_TESTS` is enabled, marking pair validation as an intended unit-test seam.
- Risks/study notes: several inlines require the wiphy lock (`lockdep_assert_wiphy`) and assume valid `vif->active_links`; callers must respect those invariants.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/nan.c`
- Purpose: configures NAN sync support, starts/stops NAN firmware context, and translates NAN-related firmware notifications to cfg80211 events.
- Important symbols/configuration: `iwl_mld_nan_supported()` checks `IWL_UCODE_TLV_CAPA_NAN_SYNC_SUPPORT`; default beacon interval is `IWL_NAN_DISOVERY_BEACON_INTERNVAL_TU`; configuration is serialized into `iwl_nan_config_cmd`.
- Startup/shutdown flow: `iwl_mld_start_nan()` globally blocks EMLSR with `IWL_MLD_EMLSR_BLOCKED_NAN`, allocates an aux station, sends `NAN_CFG_CMD`, and unwinds on failure; `iwl_mld_stop_nan()` removes the firmware context, flushes aux-sta TXQs, cancels queued NAN notifications, removes aux-sta, and unblocks EMLSR.
- Data handling: `iwl_mld_nan_config()` copies cfg80211 NAN configuration, clamps scan timing fields to 8-bit firmware limits, conditionally populates 5 GHz settings, concatenates extra NAN attrs and vendor elems into one buffer, and uses `mld_vif->aux_sta.sta_id`.
- Notification role: cluster join and DW-end handlers validate that `nan_device_vif` exists and NAN is started, then emit `cfg80211_nan_cluster_joined()` / `cfg80211_next_nan_dw_notif()`.
- Risks/study notes: band/channel handling is partly placeholder (`TODO` comments for actual DW channel). Cancellation predicates always return `true`, meaning all queued NAN notifications of that object type are purged on teardown.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/nan.h`
- Purpose: declaration surface for NAN support, lifecycle, notification handlers, and cancellation hooks.
- Integration role: lets the central notification layer register NAN handlers and lets mac80211 op callbacks drive start/change/stop.
- Important API split: start/change/stop use `ieee80211_hw` + `ieee80211_vif`; notification callbacks use raw `iwl_rx_packet`; cancel callbacks participate in async notification-object cleanup.
- Study notes: minimal header, but the existence of explicit cancel hooks shows NAN notifications are treated as persistent async work items rather than only immediate callbacks.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/notif.c`
- Purpose: central firmware-notification dispatch table plus async-notification queueing, validation, cancellation, and a few local handlers.
- Important structure/macros: `CMD_VERSIONS`/`CMD_VER_ENTRY` define per-notification ABI size/version expectations; `RX_HANDLER_*` macros declare dispatch entries, context (`SYNC` vs `ASYNC`), object ownership, and optional cancellation or validation; `DEFINE_SIMPLE_CANCELLATION` auto-generates object-id matching helpers.
- Handler table: `iwl_mld_rx_handlers[]` maps wide firmware command IDs to specific `iwl_mld_handle_*` functions, including EMLSR, ROC, scan, BT coexistence, NAN, timing, stats, and PHY/temperature notifications. Manifest order here matters for hot-path lookup performance.
- Validation and ABI role: `iwl_mld_notif_is_valid()` asks firmware for advertised notification version and checks payload length against the matching struct size. This is an important binary-compatibility gate between firmware and driver.
- Async pipeline: `iwl_mld_rx_notif()` executes sync handlers inline or steals the RX page into `iwl_async_handler_entry`, links it into `async_handlers_list`, and schedules `async_handlers_wk`; `iwl_mld_async_handlers_wk()` drains the list locklessly after splicing.
- Risks/study notes: dispatch is a linear scan over the handler table. Async ordering is intentionally weaker than RX ordering; comments explicitly note a later sync notification may run before an earlier async one. Object-based cancellation only applies to async handlers.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/notif.h`
- Purpose: declares RX entry points, async worker, cancellation helpers, and the object-type enum used by notification ownership/cancellation.
- Important symbols: `enum iwl_mld_object_type` defines the cancellation namespace (`LINK`, `STA`, `VIF`, `ROC`, `SCAN`, `FTM_REQ`, `NAN`).
- Integration role: shared contract between notification producers/consumers and teardown paths such as ROC/NAN cleanup.
- Study notes: `iwl_mld_delete_handlers()` and `iwl_mld_cancel_notifications_of_object()` are distinct; one deletes by command ID, the other by object binding.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/phy.c`
- Purpose: manages PHY context identifiers/configuration, derives effective channel definitions from chanctx usage, and sends PHY context / PHY config commands to firmware.
- Important functions: `iwl_mld_allocate_fw_phy_id()` allocates from `mld->used_phy_ids`; `iwl_mld_get_chandef_from_chanctx()` chooses `ctx->def` vs `ctx->min_def` depending on active AP/FTM/FILS use; `iwl_mld_get_fw_ctrl_pos()` converts control-channel offset into firmware bit encoding.
- Firmware ABI role: `iwl_mld_phy_fw_action()` fills `iwl_phy_context_cmd` with channel/band/width/control-position/puncture data and optional AP sub-bandwidth; `iwl_mld_send_phy_cfg_cmd()` sends `PHY_CONFIGURATION_CMD` with chain masks and calibration triggers from firmware defaults.
- Dependencies: uses mac80211 chanctx iteration, PHY firmware API definitions from `fw/api/phy-ctxt.h`, and antenna-mask helpers from the wider MLD code.
- Risks/study notes: width translation defaults to 20 MHz after `WARN`; wrong width/control-position encoding would directly break firmware channel programming. `iwl_mld_update_phy_chandef()` immediately pushes a `MODIFY` action after changing cached chandef.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/phy.h`
- Purpose: defines `struct iwl_mld_phy` and exports PHY helper APIs.
- Important layout: `fw_id` and `chandef` live inside `zeroed_on_hw_restart`, while `channel_load_by_us`, `avg_channel_load_not_by_us`, and backpointer `mld` survive restart. This split documents restart persistence expectations.
- Key helper: `iwl_mld_phy_from_mac80211()` treats `chanctx->drv_priv` as `iwl_mld_phy`.
- Integration role: channel-load fields are read by EMLSR admission logic in `mlo.c`; cleanup uses `CLEANUP_STRUCT`.
- Study notes: header comment explicitly says `avg_channel_load_not_by_us` is invalid in EMLSR, matching the reset logic in `mlo.c`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/power.c`
- Purpose: builds and sends device-level and MAC-level power-management commands, beacon-filter configuration, AP TX-power constraints, and per-link TX-power reductions.
- Device/MAC power flow: `iwl_mld_update_device_power()` derives global power-save enablement from module param `iwlmld_mod_params.power_scheme` and per-STA `ps_disabled`; `iwl_mld_update_mac_power()` builds `iwl_mac_power_cmd` through `iwl_mld_power_build_cmd()`.
- Important configuration: DTIM skipping (`iwl_mld_power_config_skip_dtim()`), keepalive minimum (`POWER_KEEP_ALIVE_PERIOD_SEC`), low-latency/P2P shorter timeouts, wowlan timeouts, and optional SMPS/LPRX/UAPSD flags based on firmware version and link parameters.
- UAPSD logic: `iwl_mld_power_configure_uapsd()` sets advanced PM, misbehaving-AP handling, QoS-no-data poll TID, snooze interval/window, or pure PS-Poll mode from queue params and debugfs override.
- Regulatory/power integration: `iwl_mld_send_ap_tx_power_constraint_cmd()` sends 6 GHz AP-type/TPE-derived constraints; `iwl_mld_set_tx_power()` sends `REDUCE_TX_POWER_CMD` in v10/v11 layout depending on firmware version.
- Risks/study notes: for MLD VIFs, the firmware consumes one VIF-wide power config, so the code picks the lowest active link’s config. That simplification may matter when active links have divergent beacon/DTIM parameters.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/power.h`
- Purpose: declaration header for device/MAC power control, beacon filtering, AP TX-power constraints, and direct TX-power setting.
- Integration role: provides the call surface for mac80211 power callbacks and other subsystems that need to reprogram beacon filtering or link power limits.
- Study notes: the API separation mirrors firmware command categories: device-wide power, per-MAC power table, per-link/AP power constraints, and generic TX-power reduction.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ptp.c`
- Purpose: exposes a PTP hardware clock backed by the device GP2 timer, including time reads, frequency/delta adjustments, wrap tracking, and firmware-assisted cross-timestamps.
- Important constants: `PTP_SCALE_FACTOR` models scaled ppm with 16 fractional bits; `IWL_PTP_GP2_WRAP`, `IWL_PTP_WRAP_TIME`, and `IWL_PTP_WRAP_THRESHOLD_USEC` govern wrap detection and maintenance work.
- Time model: `iwl_mld_ptp_get_adj_time()` converts base GP2 time to adjusted nanoseconds using `scale_update_gp2`, `scale_update_adj_time_ns`, `delta`, `scaled_freq`, and `wrap_counter`; `iwl_mld_ptp_update_new_read()` detects wraparound versus stale reads.
- Kernel integration: `iwl_mld_ptp_init()` fills `ptp_clock_info`, registers `iwlwifi-PTP`, and installs `gettime64`, `adjtime`, `adjfine`, and `getcrosststamp`; `iwl_mld_ptp_remove()` unregisters and cancels delayed work.
- Firmware ABI role: `iwl_mld_get_crosstimestamp_fw()` sends `WNM_PLATFORM_PTM_REQUEST_CMD` with `CMD_WANT_SKB` and parses `iwl_synced_time_rsp` to obtain synchronized GP2 and platform timestamps.
- Risks/study notes: GP2 is read in microseconds but some firmware responses expose 10 ns units and are down-converted. Correctness depends on locking around adjustment state and on periodic delayed work to avoid silent wrap loss.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ptp.h`
- Purpose: defines `struct ptp_data` state and exports PTP lifecycle/time-adjustment helpers.
- Important fields: adjustment lock, `delta`, scale anchor (`scale_update_gp2`, `scale_update_adj_time_ns`), `scaled_freq`, wrap tracking (`last_gp2`, `wrap_counter`), and hourly delayed work.
- Integration role: embedded in `struct iwl_mld`; used both by the PTP clock implementation and monitor-mode RX timestamp conversion in `rx.c`.
- Study notes: comment documents the wrap-tracking worker as “detect workarounds”; context shows this means wraparounds.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/regulatory.c`
- Purpose: loads BIOS/UEFI regulatory tables and programs firmware with SAR, geo-SAR, SGOM, PPAG, LARI, AP-type, and TAS configuration.
- BIOS/firmware integration: `iwl_mld_get_bios_tables()` gathers PPAG/WRDS/EWRD/WGDS/UATS/UNEB/phy-filter data, logs absence without hard-failing most cases, and enforces the “WGDS requires WRDS” invariant.
- Important ABI/version handling: `iwl_mld_geo_sar_init()`, `iwl_mld_config_sar_profile()`, `iwl_mld_ppag_send_cmd()`, and `iwl_mld_configure_lari()` all branch on firmware command version and sometimes BIOS-supported revision, filling different command layouts accordingly.
- Configuration flow: `iwl_mld_init_sar()` chooses default chain profiles and then initializes geo SAR; `iwl_mld_init_sgom()`, `iwl_mld_init_ppag()`, `iwl_mld_init_ap_type_tables()`, and `iwl_mld_init_tas()` each push one firmware programming stage if prerequisite BIOS or capability data exists.
- Dependencies: regulatory helpers from `fw/regulatory.h`, ACPI/UEFI DSM readers, DMI vendor checks for TAS approval, and multiple firmware groups/commands.
- Risks/study notes: this file is heavily ABI-sensitive. Many “unsupported version” branches `WARN` and fail. Several commands silently no-op on absent tables/unsupported policies, so tracing actual programmed state requires watching both BIOS data presence and firmware command versions.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/regulatory.h`
- Purpose: public declarations for regulatory initialization and SAR/LARI/AP-type/TAS programming.
- Integration role: called during device bring-up and when SAR profiles change.
- Study notes: API grouping reflects regulatory stages: BIOS discovery, per-feature initialization, and explicit SAR profile reconfiguration.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/roc.c`
- Purpose: implements remain-on-channel lifecycle for P2P-device and station/hotspot use, with auxiliary station management and EMLSR blocking/unblocking around ROC activity.
- Important flow: `iwl_mld_start_roc()` maps mac80211 ROC type to firmware `enum iwl_roc_activity`, ensures only one ROC per activity type, blocks EMLSR on all relevant VIFs, creates an aux STA, fills `iwl_roc_req`, and sends `ROC_CMD`.
- Teardown: `iwl_mld_cancel_roc()` sends a remove command, cancels queued async notifications for the ROC object, and calls `iwl_mld_destroy_roc()`; destruction resets `roc_activity`, unblocks EMLSR, waits with `synchronize_net()`, flushes aux-sta TXQs, and removes the aux STA.
- Notification role: `iwl_mld_handle_roc_notif()` finds the owning VIF by activity, tolerates races with cancellation, calls `ieee80211_ready_on_channel()` on successful start, and otherwise expires or destroys ROC then notifies mac80211.
- Dependencies: cfg80211/mac80211 ROC APIs, aux STA helpers, notification cancellation infrastructure, and EMLSR policy from `mlo.c`.
- Risks/study notes: start path blocks EMLSR across active interfaces before aux-sta allocation; some error paths return without obvious immediate unblock in this file, so surrounding caller expectations matter.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/roc.h`
- Purpose: declaration header for ROC start/cancel entry points and ROC firmware notification handling.
- Integration role: used by mac80211 op callbacks and notification dispatch.
- Study notes: small header, but ROC is tied into notification-object cancellation through `notif.c`, not exposed here.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/rx.c`
- Purpose: main RX datapath for MPDUs plus monitor-mode PHY/radiotap decoding, PN/duplicate validation, BA timeout upkeep, crypto status mapping, reordering, RXQ sync, and zero-length PSDU reporting.
- Important fast-path pieces: `iwl_mld_rx_mpdu()` validates lengths, fills PHY data, allocates skb, resolves STA/link context, handles CRC/FIFO status, timestamps, crypto, skb construction, timesync interception, reorder, and finally passes frames to mac80211 via `iwl_mld_pass_packet_to_mac80211()`.
- Security/data integrity: `iwl_mld_check_pn()` performs per-queue/TID PN validation for CCMP/GCMP; `iwl_mld_is_dup()` tracks sequence/subframe indices for duplicate suppression and A-MSDU same-PN allowance; `iwl_mld_rx_mgmt_prot()` handles protected beacon/BIGTK verification failures and reports to cfg80211/mac80211.
- Radiotap/monitor role: extensive helpers decode VHT/HE/EHT/UHR-related PHY metadata, including vendor TLVs and optional PTP-derived `mactime`; `iwl_mld_handle_phy_air_sniffer_notif()` pairs PHY-only notifications with later MPDUs or emits zero-length PSDUs via `iwl_mld_no_data_rx()`.
- RXQ synchronization: `iwl_mld_sync_rx_queues()` sends `TRIGGER_RX_QUEUES_NOTIF_CMD` with an internal cookie/payload and waits for per-queue acknowledgements; `iwl_mld_handle_rx_queues_sync_notif()` validates cookie/type and performs queue-specific actions such as `iwl_mld_del_ba()`.
- Risks/study notes: this file is extremely stateful and ABI-sensitive. Correct interpretation of `rate_n_flags`, PHY-notification pairing, padding/crypto stripping, and checksum preservation all affect packet correctness. Monitor mode changes behavior materially, especially around bad frames and radiotap enrichment.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/rx.h`
- Purpose: declarations for RX MPDU handling, RX queue synchronization, mac80211 handoff, and PHY air-sniffer notifications.
- Important ABI/configuration: defines `enum iwl_mld_internal_rxq_notif_type`, packed `struct iwl_mld_internal_rxq_notif`, and `struct iwl_mld_rx_queues_sync` cookie/state tracking used for inter-RX-queue coordination.
- Integration role: shared between RX datapath code and any subsystem that needs to synchronize RSS queues before mutating reorder/BA state.
- Study notes: header guard comment ends with `__iwl_mld_agg_h__`, which looks like a stale typo rather than functional logic.
