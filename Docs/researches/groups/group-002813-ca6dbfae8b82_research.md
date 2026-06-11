## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/scan.c`
- Purpose: builds, submits, aborts, and completes UMAC scan flows for regular, scheduled, netdetect-like, and internal MLO scans; also owns channel survey collection and traffic/load-aware scan policy.
- Important symbols: `enum iwl_mld_scan_type`, `scan_timing[]`, `struct iwl_mld_scan_params`, `iwl_mld_get_scan_type()`, `iwl_mld_scan_build_probe_req()`, `iwl_mld_scan_build_cmd()`, versioned handlers `iwl_mld_scan_umac_v17/v18`, notification handlers `iwl_mld_handle_scan_*()`, survey helpers `iwl_mld_handle_channel_survey_notif()` / `iwl_mld_mac80211_get_survey()`.
- Dependencies/integration: tightly coupled to mac80211/cfg80211 request types, MLO link/vif helpers, firmware scan command layouts from `fw/api/scan.h`, host command send/wait paths, and scan state stored in `mld->scan`. Statistics-derived traffic load from `stats.c` feeds scan fragmentation decisions.
- Risks: heavy policy branching around 6 GHz, PSC/non-PSC handling, EBS, fragmented scans, and P2P GO coexistence; several `TODO: CDB` markers show multi-radio behavior is incomplete; `iwl_mld_scan_cmd_set_channels()` zeroes PSC flags before later forcing passive for 6 GHz, so channel flag evolution is subtle and easy to misread.
- Study notes: follow the flow `_iwl_mld_single_scan_start()` -> `iwl_mld_scan_build_probe_req()` -> `iwl_mld_scan_build_cmd()` -> version handler -> firmware; then read `iwl_mld_handle_scan_complete_notif()` to see how UID/status bookkeeping closes the loop.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/scan.h`
- Purpose: public scan API and scan-state definitions for the MLD opmode.
- Important symbols: exported entry points for regular/scheduled/internal MLO scan start/stop and notification handling; `iwl_mld_scan_max_template_size()` computes probe-template payload budget against `SCAN_OFFLOAD_PROBE_REQ_SIZE`.
- Configuration/state: `enum iwl_mld_scan_status`, scheduled-scan pass-all state enum, `enum iwl_mld_traffic_load`, and `struct iwl_mld_scan` define restart-cleared vs restart-persistent scan state through `struct_group(zeroed_on_hw_restart, ...)`.
- Integration role: consumers in the rest of the driver rely on `mld->scan` for UID tracking, passive 6 GHz scan timing, traffic load, and firmware command buffer metadata.
- Study notes: this header is the quickest map for which scan fields survive firmware restart and which notifications/mac80211 callbacks scan.c is expected to drive.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/session-protect.c`
- Purpose: manages firmware “session protection” reservations, mainly around association/TDLS timing windows.
- Important symbols: `iwl_mld_handle_session_prot_notif()`, `_iwl_mld_schedule_session_protection()`, synchronous wrapper `iwl_mld_start_session_protection()`, and `iwl_mld_cancel_session_protection()`.
- Dependencies/integration: uses per-vif `session_protect` state, link-to-fw-id mapping, `SESSION_PROTECTION_CMD` / `SESSION_PROTECTION_NOTIF`, and `iwl_notification_wait` to block until a start indication for a specific link arrives.
- Risks: code assumes a single active link (`WARN(hweight16(vif->active_links) > 1, ...)`); state transitions depend on notification ordering and jiffies-based derived expiry rather than authoritative FW remaining time.
- Study notes: read the notification handler first, then `_iwl_mld_schedule_session_protection()`; the rest is mainly sync/async wrappers around that state machine.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/session-protect.h`
- Purpose: header for session-protection APIs plus lightweight state object.
- Important symbols: `struct iwl_mld_session_protect` (`end_jiffies`, `duration`, `session_requested`) and default timing constants `IWL_MLD_SESSION_PROTECTION_ASSOC_TIME_MS` / `...MIN_TIME_MS`.
- Integration role: documents why this facility exists before association and for TDLS, and exposes async/sync/cancel entry points to the rest of the MLD code.
- Risks/study notes: comments say `duration` is “in tu” while API parameters are named `*_MS`; the C file converts milliseconds to TU when building the firmware command, so keep unit boundaries straight.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/sta.c`
- Purpose: core station lifecycle code for peer link STAs and internal FW-only STAs, plus capability translation, duplicate/MPDU accounting setup, and link add/remove/update flows.
- Important symbols: `iwl_mld_fw_sta_id_from_link_sta()`, `iwl_mld_add_sta()/remove_sta()`, `iwl_mld_add_link_sta()/remove_link_sta()`, `iwl_mld_update_link_stas()`, `iwl_mld_add_internal_sta()` family, PPE parsing helpers, and `iwl_mld_count_mpdu_{rx,tx}()`.
- Dependencies/integration: uses mac80211 link/STA structures, FW STA config/remove commands, TXQ allocation/removal, BAID/key/TLC subsystems, MLO link activation, and recovery-aware ID persistence through `mld->fw_id_to_link_sta`.
- Risks: many paths are restart-sensitive and rely on RCU/link-id invariants; `iwl_mld_send_sta_cmd()` does version-specific struct reinterpretation and field relocation; PPE parsing and nominal-padding fallback are standards-heavy and easy to regress.
- Study notes: separate the file mentally into four blocks: STA config capability packing, external STA lifecycle, internal STA lifecycle, and MPDU/TPT counters. `iwl_mld_update_link_stas()` is the best summary of cross-subsystem coordination.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/sta.h`
- Purpose: public station data structures and helpers for MLD/link STA state and internal STA management.
- Important symbols: `struct iwl_mld_link_sta`, `struct iwl_mld_sta`, duplicate tracking `struct iwl_mld_rxq_dup_data`, per-queue MPDU counters, `iwl_mld_int_sta`, dereference/iteration helpers, and cleanup helpers tied to embedded `drv_priv`.
- Integration role: this is the ownership map between mac80211 objects and driver-private STA/link state, including restart-persistent pieces like FW IDs and PN storage.
- Risks: comments distinguish non-MLO vs MLO pointer conventions (`deflink` vs `link[]`), which matter for cleanup and test code; misuse outside wiphy/RCU expectations will race.
- Study notes: the `struct_group(zeroed_on_hw_restart, ...)` split is key to understanding recovery behavior.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/stats.c`
- Purpose: requests firmware statistics, converts them into mac80211 station info, and uses periodic stats to drive signal/CQM/EMLSR/scan traffic-load decisions.
- Important symbols: `iwl_mld_send_fw_stats_cmd()`, `iwl_mld_fw_stats_to_mac80211()`, `iwl_mld_sta_stats_fill_txrate()`, `iwl_mld_request_periodic_fw_stats()`, `iwl_mld_handle_stats_oper_notif()`, traffic-load helpers `iwl_mld_stats_load_percentage()` / `...recalc_traffic_load()`.
- Dependencies/integration: relies on system/statistics firmware notifications, `mld->fw_id_to_link_sta`, `scan.c`’s `mld->scan.traffic_load`, EMLSR APIs, and mac80211 `station_info`/CQM callbacks.
- Risks: `iwl_mld_mac80211_sta_statistics()` explicitly bails out for multi-active-link EMLSR cases, so reported stats are incomplete in that mode; load percentage uses deltas between periodic notifications and ignores short windows under 500 ms.
- Study notes: read three layers separately: on-demand stats collection, txrate decoding from `last_rate_n_flags`, and periodic-stat side effects on scan/EMLSR behavior.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/stats.h`
- Purpose: public prototypes for periodic stats control, station statistics export, firmware stats handlers, and FW-side stats clearing.
- Integration role: connects generic MLD code to statistics-driven behavior without exposing internal helper details.
- Study notes: minimal header; the real data coupling is via `mld->scan.traffic_load` in `scan.h`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/Makefile`
- Purpose: KUnit build glue for the MLD test module.
- Important configuration: `iwlmld-tests-y += module.o hcmd.o utils.o link.o rx.o agg.o link-selection.o`; `ccflags-y += -I$(src)/../`; build gated by `CONFIG_IWLWIFI_KUNIT_TESTS`.
- Integration role: only the listed tests compile into the test object, so current KUnit coverage in this subset is limited to host-command naming, link logic, RX duplicate/reorder logic, and shared test utilities.
- Study notes: no unit tests in this subset for scan/session-protect/stats/thermal/time_sync/tlc.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/agg.c`
- Purpose: table-driven KUnit coverage for reorder-buffer behavior in aggregation/RX reordering code.
- Important symbols: `reorder_buffer_cases[]`, stubs `fake_iwl_mld_pass_packet_to_mac80211()` / `fake_iwl_mld_fw_sta_id_mask()`, setup helpers for MPDU descriptors, SKBs, BA data, and `test_reorder_buffer()`.
- Dependencies/integration: exercises `iwl_mld_reorder()` via synthetic `iwl_mld_baid_data`, fake STA/VIF/test harness helpers from `utils.c`, and static stubs to observe packet release order.
- Risks: tests assume one RX queue and one BA window size; they verify ordering, storage count, and head SN, but not timing/pathological concurrency.
- Study notes: useful executable spec for how old SN, duplicate, A-MSDU, wraparound, and gap-filling cases are expected to behave.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/hcmd.c`
- Purpose: sanity checks for host-command metadata tables used by the MLD code.
- Important symbols: `test_hcmd_names_sorted()` and `test_hcmd_names_for_rx()`.
- Dependencies/integration: depends on exported `iwl_mld_groups`, `global_iwl_mld_goups_size`, `iwl_mld_rx_handlers`, and generic `iwl_get_cmd_string()` lookup.
- Risks: typo-like global name `global_iwl_mld_goups_size` comes from production code/API and the test matches it; test only validates ordering and lookup presence, not semantic correctness.
- Study notes: lightweight guard against stale command tables causing “UNKNOWN” RX handler names.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/link-selection.c`
- Purpose: KUnit coverage for link grading and EMLSR link-pair admissibility logic.
- Important symbols: `link_grading_cases[]`, `test_link_grading()`, `link_pair_cases[]`, `test_iwl_mld_link_pair_allows_emlsr()`.
- Dependencies/integration: drives production functions `iwl_mld_get_link_grade()` and `iwl_mld_emlsr_pair_state()` with synthetic MLO associations, channel contexts, beacon IEs, and PHY channel-load values.
- Risks: fixtures cover only selected bandwidth/load/same-band cases; they do not validate runtime interaction with scan/statistics-driven link changes.
- Study notes: very helpful for understanding which inputs matter to link selection: signal, QBSS channel util, per-PHY channel load, bandwidth ratio, low-latency state, and same-band constraints.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/link.c`
- Purpose: KUnit tests for missed-beacon handling.
- Important symbols: `missed_beacon_cases[]`, stubbed `fake_ieee80211_connection_loss()`, and `test_missed_beacon()`.
- Dependencies/integration: uses synthetic `iwl_missed_beacons_notif` packets and MLO/non-MLO association helpers.
- Risks: current coverage is narrow; EMLSR-specific expectations are still marked TODO and only disconnect/no-disconnect paths are asserted.
- Study notes: confirms missed-beacon logic is expected to act through mac80211 `ieee80211_connection_loss()` rather than direct state mutation in production.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/module.c`
- Purpose: module boilerplate for the KUnit test bundle.
- Important configuration: imports `IWLWIFI` namespace, sets GPL license and module description.
- Integration role: required for standalone KUnit module linkage; no runtime logic.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/rx.c`
- Purpose: KUnit coverage for duplicate-frame detection logic.
- Important symbols: `is_dup_cases[]`, `setup_dup_data_state()`, `setup_rx_pkt()`, `test_is_dup()`.
- Dependencies/integration: tests production `iwl_mld_is_dup()` using synthetic headers and `iwl_rx_mpdu_desc`, with per-STA duplicate state installed through test helpers.
- Risks: assumes queue 0 and synthetic frame shapes; validates `RX_FLAG_DUP_VALIDATED` / `RX_FLAG_ALLOW_SAME_PN` outcomes but not downstream reorder interactions.
- Study notes: good reference for driver expectations around retry bit, QoS/non-QoS TID mapping, multicast bypass, and A-MSDU subframe PN reuse rules.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/utils.c`
- Purpose: shared KUnit scaffolding to instantiate minimal `iwl_mld`, vif/link/STA/chanctx objects, synthetic packets, and common channel definitions.
- Important symbols: `iwlmld_kunit_test_init()`, `iwlmld_kunit_add_vif()/add_link()/add_chanctx()`, association helpers, `iwlmld_kunit_setup_sta()`, `iwlmld_kunit_assoc_emlsr()`, `iwlmld_kunit_get_phy_of_link()`.
- Dependencies/integration: directly uses production allocation helpers like `iwl_construct_mld()`, FW ID allocators, and driver private layout assumptions for vif/sta/link objects.
- Risks: intentionally does not model full opmode state; some comments note missing pieces (`hw->priv`, TXQ init, HE/EHT revisit). Tests built on it should not be mistaken for full-stack behavior.
- Study notes: best place to understand minimal invariants the production code expects from vif/link/sta structures in unit tests.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/utils.h`
- Purpose: declarations and macros for the KUnit test harness plus canned channels/chandefs.
- Important symbols: allocation/assert macros, `struct iwl_mld_kunit_link`, `CHANDEF_LIST` with predefined 2/5/6 GHz channel defs, packet creation helper macro, and utility prototypes.
- Integration role: keeps tests declarative by centralizing shared topology/channel fixtures.
- Study notes: the fixed chandefs are also validated by a small KUnit suite at the bottom of `utils.c`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/thermal.c`
- Purpose: thermal/CT-kill and cTDP integration with firmware and optional Linux thermal framework.
- Important symbols: notification handlers `iwl_mld_handle_ct_kill_notif()` / `iwl_mld_handle_temp_notif()`, threshold programming `iwl_mld_config_temp_report_ths()`, thermal-zone callbacks, cTDP control `iwl_mld_config_ctdp()`, initialization/exit functions.
- Dependencies/integration: uses PHY thermal firmware commands/notifications, delayed work for CT-kill exit, BIOS power-limit query, and optional `CONFIG_THERMAL` registration of thermal zone and cooling device.
- Risks: large parts are `#ifdef CONFIG_THERMAL`; behavior differs significantly with/without thermal core. cTDP budget mapping is a linear scaling heuristic from platform max budget, not FW-reported capability.
- Study notes: read the non-`CONFIG_THERMAL` notification path first, then the optional kernel thermal hooks; they are layered cleanly.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/thermal.h`
- Purpose: public thermal API and optional cooling-device state definition.
- Important symbols: `struct iwl_mld_cooling_device` under `CONFIG_THERMAL`, plus prototypes for temp notifications, threshold config, and lifecycle.
- Integration role: thin boundary between core MLD object and thermal support.
- Study notes: only `iwl_mld_config_ctdp()` is thermal-framework-specific in the header.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/time_sync.c`
- Purpose: manages one-peer firmware time-sync/timing-measurement support, queues matching frames, and stamps them with PTP-adjusted hardware timestamps on notification/confirm events.
- Important symbols: `iwl_mld_time_sync_config()`, `iwl_mld_time_sync_fw_config()`, `iwl_mld_time_sync_frame()`, queue matcher `iwl_mld_time_sync_find_skb()`, handlers `iwl_mld_handle_time_msmt_notif()` / `iwl_mld_handle_time_sync_confirm_notif()`.
- Dependencies/integration: relies on `mld->time_sync`, PTP adjustment helper `iwl_mld_ptp_get_adj_time()`, timing-measurement/FTM frame predicates, SKB queues, and firmware notifications carrying `t1..t4`.
- Risks: firmware supports only one peer; unmatched queued frames are dropped if notifications arrive out of order or never arrive; queue operations happen under RCU with internal SKB queue locking semantics, so ordering assumptions are important.
- Study notes: the queue is keyed by peer address and dialog token; RX path stamps `hwtstamp` plus `ack_tx_hwtstamp`, TX confirm path stamps `hwtstamp` plus `ack_hwtstamp`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/time_sync.h`
- Purpose: header for time-sync state and exported entry points.
- Important symbols: `struct iwl_mld_time_sync_data` with `peer_addr`, `active_protocols`, and queued `frame_list`.
- Integration role: exposes configuration, firmware reprog, deinit, frame interception, and both notification handlers.
- Study notes: no locking details here; those live in the C file via RCU + SKB queue operations.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tlc.c`
- Purpose: builds and sends transmit link configuration (rate/capability) commands to firmware, handles TLC update notifications, and derives AMSDU limits per TID.
- Important symbols: capability translators `iwl_mld_get_tlc_cmd_flags()`, `iwl_mld_fill_{vht,he,eht}_rates()`, version converters `...to_v5()` / `...to_v4()`, sender `iwl_mld_send_tlc_cmd()`, public `iwl_mld_config_tlc_{link,phy}()`, and notification handler `iwl_mld_handle_tlc_notif()`.
- Dependencies/integration: uses STA/link state, local interface HE/EHT/UHR caps, PHY mapping, firmware TLC command versions 4/5/6, and updates mac80211 aggregate limits from firmware AMSDU decisions.
- Risks: standards-heavy capability merging across HT/VHT/HE/EHT/UHR, plus command-version downgrades that transform struct layout and `sta_mask` semantics; AMSDU sizing depends on TX FIFO size and link/LMAC topology.
- Study notes: understand TLC in two halves: outbound capability/rate packing on association/phy updates, and inbound FW-selected rate/AMSDU updates adjusting mac80211 aggregates.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tlc.h`
- Purpose: public TLC API.
- Important symbols: link/global TLC configuration functions, TLC notification handler, debug DHC send helper, and PHY-update hook.
- Integration role: used by station/link management code when STA state or channel context changes.
- Study notes: minimal surface; real semantics are in `tlc.c` and in the FW RS/TLC command definitions.
