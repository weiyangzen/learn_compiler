## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/sta.c`
- Purpose: core station-management implementation for `iwlwifi/mvm`: add/update/remove stations in firmware, allocate/free TX queues, manage RX/TX BA aggregation, install/remove keys, handle AP power-save interactions, and create internal stations (aux/sniffer/broadcast/multicast).
- Important symbols: `iwl_mvm_sta_send_to_fw()` builds `ADD_STA`; `iwl_mvm_find_free_sta_id()` manages FW station-table slots; `iwl_mvm_sta_alloc_queue()` / `iwl_mvm_tvqm_enable_txq()` split legacy DQA vs new TX API paths; `iwl_mvm_sta_rx_agg()` and `iwl_mvm_sta_tx_agg*()` manage BA sessions; `iwl_mvm_set_sta_key()` / `iwl_mvm_remove_sta_key()` program crypto state; `tid_to_mac80211_ac[]` is the visible TID→AC policy.
- Dependencies: heavy use of `mac80211` station/link state, firmware capability checks (`fw_has_api`, `fw_has_capa`, command version lookups), transport queue primitives (`iwl_trans_txq_*`), and kernel concurrency primitives (`mutex`, RCU, spinlocks, timers, workqueues).
- Integration role: this is the glue between mac80211 station lifecycle callbacks and firmware station/queue state. It also exposes shared services used by other mvm areas, e.g. TDLS teardown safety, CSA/client-absent TX disable, time-event ROC cleanup, and thermal TX protection via per-station flags.
- Risks: the file carries two major compatibility matrices at once: old/new station API, old/new TX API, and old/new RX BA handling. State is split across FW, `mvm->queue_info`, per-station `tid_data`, and RCU maps, so failures can produce subtle desyncs. Internal stations occupy `fw_id_to_mac_id[]` with `ERR_PTR(-EINVAL)`, so all readers must tolerate non-NULL error pointers.
- Study notes: read along the lifecycle edges: `iwl_mvm_add_sta()` → `iwl_mvm_sta_init()` → `iwl_mvm_sta_send_to_fw()`, then `iwl_mvm_rm_sta()`. For queue logic, compare legacy DQA helpers (`iwl_mvm_inactivity_check()`, queue sharing/unsharing) with TVQM-only paths. For RX agg, note the switch from `ADD_STA`-based BAID allocation to `RX_BAID_ALLOCATION_CONFIG_CMD`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/sta.h`
- Purpose: public station-management interface and data-model definition for the MVM driver.
- Important symbols/configuration: `struct iwl_mvm_sta` is the central per-station state object; `struct iwl_mvm_tid_data` tracks sequence numbers, queue ownership, and BA state; `enum iwl_mvm_agg_state` defines the TX aggregation state machine; `struct iwl_mvm_int_sta` models firmware-only stations; `struct iwl_mvm_sta_state_ops` abstracts non-MLD vs MLD station-state callbacks.
- Dependencies: includes `mac80211`, `iwl-trans.h`, `fw-api.h`, and `rs.h`; comments explicitly document locking and lifecycle expectations that the `.c` side relies on.
- Integration role: this header is the contract between station logic and the rest of MVM. Other subsystems consume declarations for queue setup, aggregation, power-save updates, internal stations, broadcast/multicast handling, and MLD-specialized variants.
- Risks: the structure is concurrency-sensitive; comments say `tid_data` is touched from softirq and sleepable contexts, so the embedded spinlock is fundamental. The same struct also mixes legacy single-link and MLO/link-array state, increasing mental load.
- Study notes: the DOC blocks are unusually valuable here. They explain DQA queueing, FW station-table semantics, locking, restart behavior, AP powersave, and why `fw_id_to_mac_id[]` can legally contain `ERR_PTR` values.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tdls.c`
- Purpose: TDLS peer accounting and TDLS channel-switch control.
- Important symbols: `iwl_mvm_teardown_tdls_peers()` forces teardown requests; `iwl_mvm_tdls_sta_count()` and `iwl_mvm_recalc_tdls_state()` keep TDLS-related power/FW config in sync; `iwl_mvm_tdls_config()` sends `TDLS_CONFIG_CMD`; `iwl_mvm_tdls_config_channel_switch()` builds and sends `TDLS_CHANNEL_SWITCH_CMD`; `iwl_mvm_tdls_update_cs_state()` maintains the visible state machine.
- Dependencies: depends on `mvm->fw_id_to_mac_id[]` station lookup, TDLS state stored in `mvm->tdls_cs`, time-event/session-protection helpers from `time-event.*`, and mac80211 TDLS entry points/callbacks.
- Integration role: TDLS here is layered on top of station management and power/time-event support. It reuses station IDs, vif ownership, and delayed work to coordinate off-channel TDLS operation with the rest of channel scheduling.
- Risks: only one switching peer is supported at a time; the state machine rejects overlapping actions aggressively. The code depends on DTIM timing and delayed retries, so races around peer removal, stale responses, or channel-return timing are explicit concerns.
- Study notes: trace the state machine strings in `iwl_mvm_tdls_cs_state_str()` alongside `iwl_mvm_tdls_check_action()`. The main flow is request/response orchestration rather than peer creation; peer lifetime itself stays in station code.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/testmode.h`
- Purpose: netlink testmode ABI definitions for MVM-specific testing hooks.
- Important symbols/configuration: `enum iwl_mvm_testmode_attrs` defines attributes carried inside `NL80211_ATTR_TESTDATA`; `enum iwl_mvm_testmode_commands` currently exposes `IWL_MVM_TM_CMD_SET_NOA` and `IWL_MVM_TM_CMD_SET_BEACON_FILTER`.
- Dependencies: no code dependencies in this file, but it is ABI-facing because enum values become userspace-visible contract.
- Integration role: this header is the schema for any testmode implementation elsewhere in the driver.
- Risks: changing enum order or semantics would break userspace tooling. The attribute set is intentionally small and appears fixed-position.
- Study notes: since only declarations are visible here, treat this as ABI surface, not behavior. Real semantics live where these attrs/commands are parsed.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tests/Makefile`
- Purpose: KUnit build wiring for the MVM test module.
- Important symbols/configuration: `iwlmvm-tests-y += module.o hcmd.o`; `obj-$(CONFIG_IWLWIFI_KUNIT_TESTS) += iwlmvm-tests.o`.
- Dependencies: gated entirely by `CONFIG_IWLWIFI_KUNIT_TESTS`.
- Integration role: composes a small standalone test object from the visible test sources.
- Risks: minimal; the main concern is keeping the object list aligned with available tests.
- Study notes: this confirms the test subset here is KUnit-only and currently very small.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tests/hcmd.c`
- Purpose: KUnit regression check for host-command name table ordering.
- Important symbols: `test_hcmd_names_sorted()` iterates `iwl_mvm_groups`/`iwl_mvm_groups_size` and asserts each `iwl_hcmd_arr.arr` is sorted by `cmd_id`; `kunit_test_suite(hcmd_names)` registers the suite.
- Dependencies: relies on `../mvm.h` exporting `iwl_mvm_groups` metadata, and on `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")` for symbol namespace access.
- Integration role: protects table ordering invariants that likely matter for lookup helpers or debug name resolution elsewhere in MVM.
- Risks: it only checks monotonic order, not completeness, uniqueness, or correctness of names. If arrays are sparse or duplicated but sorted, the test still passes.
- Study notes: this is a maintenance test for metadata, not runtime radio behavior.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tests/module.c`
- Purpose: module boilerplate for the KUnit test binary.
- Important symbols/configuration: `MODULE_LICENSE("GPL")`, `MODULE_DESCRIPTION("kunit tests for iwlmvm")`.
- Dependencies: Linux module infrastructure only.
- Integration role: gives the aggregated KUnit object a valid loadable module wrapper.
- Risks: none beyond standard module metadata.
- Study notes: no test logic lives here.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-event.c`
- Purpose: firmware time-event/session-protection/remain-on-channel engine for MVM, including CSA handling and ROC cleanup.
- Important symbols: `iwl_mvm_te_clear_data()` resets TE bookkeeping; `iwl_mvm_time_event_send_add()` is the common add path; `iwl_mvm_protect_session()` and `iwl_mvm_schedule_session_protection()` keep the device present for association; `iwl_mvm_start_p2p_roc()` / `iwl_mvm_stop_roc()` manage ROC; `iwl_mvm_schedule_csa_period()` handles channel-switch absence windows; RX handlers (`iwl_mvm_rx_time_event_notif()`, `iwl_mvm_rx_roc_notif()`, `iwl_mvm_rx_session_protect_notif()`) reconcile FW notifications.
- Dependencies: broad coupling to vif state, station/queue cleanup (`iwl_mvm_flush_sta`, bcast/aux station removal), firmware notification wait framework, command-version checks for `ROC_CMD` and `SESSION_PROTECTION_CMD`, and mac80211 ROC/CSA callbacks.
- Integration role: this file is the scheduler-facing control plane that other features lean on: association protection, P2P ROC, HS2.0 aux ROC, CSA absence, and TDLS protection all pass through it.
- Risks: notification ordering matters a lot; the code explicitly works around races where start/end notifications can arrive around command responses or explicit removals. `te_data->id` is reused for different meanings under session protection, which is compact but easy to misuse.
- Study notes: separate three mechanisms when reading: classic `TIME_EVENT_CMD`, newer `SESSION_PROTECTION_CMD`, and `ROC_CMD`/hotspot ROC. Cleanup paths intentionally converge in `iwl_mvm_cleanup_roc()` and `__iwl_mvm_remove_time_event()`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-event.h`
- Purpose: declarations and high-level contract for time events, session protection, ROC, and CSA period scheduling.
- Important symbols/configuration: public helpers `iwl_mvm_protect_session()`, `iwl_mvm_stop_session_protection()`, `iwl_mvm_start_p2p_roc()`, `iwl_mvm_stop_roc()`, `iwl_mvm_schedule_csa_period()`, `iwl_mvm_schedule_session_protection()`; constants `IWL_MVM_TE_SESSION_PROTECTION_MAX_TIME_MS` and `_MIN_TIME_MS`; inline `iwl_mvm_te_scheduled()`.
- Dependencies: includes `fw-api.h` and `mvm.h`; comments document the firmware add/response/start notification flow.
- Integration role: shared interface consumed by TDLS, association/channel-switch flows, and ROC callers.
- Risks: the API abstracts multiple firmware mechanisms behind similar names, so call-site intent matters. Header comments are important to avoid confusing “scheduled”, “running”, and “started”.
- Study notes: the doc comments explain the conceptual model better than the implementation: send command, capture UID, then wait for start notification if needed.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-sync.c`
- Purpose: time-synchronization support for timing measurement / FTM exchanges with firmware-generated timestamps.
- Important symbols: `iwl_mvm_init_time_sync()` initializes the pending-frame queue; `iwl_mvm_time_sync_msmt_event()` attaches T2/T3 RX-side timestamps; `iwl_mvm_time_sync_msmt_confirm_event()` attaches T1/T4 TX/ACK timestamps; `iwl_mvm_time_sync_config()` programs firmware peer/protocol selection.
- Dependencies: depends on `iwl_time_sync_data` state inside `mvm`, `iwl_mvm_ptp_get_adj_time()` for clock-domain adjustment, firmware notifications carrying split hi/lo timestamp fields, and mac80211 RX/TX status reporting APIs.
- Integration role: bridges firmware timing-measurement notifications back into normal skb delivery so upper layers see hardware timestamps on the corresponding action frames.
- Risks: only one peer is supported, and the code assumes at most one meaningful queued skb; unmatched queued frames are dropped as obsolete. Matching is based on peer MAC plus dialog token, so duplicate-token corner cases could matter.
- Study notes: the queue discipline is intentionally lossy. `iwl_mvm_time_sync_find_skb()` dequeues until it finds a match, discarding older unmatched frames.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/time-sync.h`
- Purpose: public interface for time-sync support and inline frame-enqueue helper.
- Important symbols/configuration: declarations for init/config/RX handlers; inline `iwl_mvm_time_sync_frame()` enqueues timing-measurement or FTM skbs when the peer matches `mvm->time_sync.peer_addr`.
- Dependencies: `mvm.h`, `linux/ieee80211.h`, and the `frame_list` queue managed in the `.c` file.
- Integration role: likely used on TX/RX paths to mark candidate frames that later firmware timestamp notifications will complete.
- Risks: the inline helper queues raw skb pointers with no deduplication or size bound visible here.
- Study notes: the header makes the feature model clear: configuration selects one peer, and matching frames are siphoned into a side queue for later timestamp completion.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tt.c`
- Purpose: thermal throttling and cTDP management, including CT Kill entry/exit, dynamic SMPS, TX protection/backoff, and Linux thermal framework integration.
- Important symbols: `iwl_mvm_enter_ctkill()` / `iwl_mvm_exit_ctkill()` gate hard thermal shutdown; `iwl_mvm_get_temp()` abstracts temperature retrieval across firmware versions; `iwl_mvm_tt_handler()` applies policy thresholds; `iwl_mvm_ctdp_command()` sends `CTDP_CONFIG_CMD`; `iwl_mvm_send_temp_report_ths_cmd()` exports trip thresholds to firmware; `iwl_mvm_thermal_initialize()` / `iwl_mvm_thermal_exit()` manage subsystem lifetime.
- Dependencies: firmware temperature notifications and commands, transport/RF-ID info for budget selection, station iteration for per-station TX protection, SMPS update hooks, and optional `CONFIG_THERMAL` interfaces for thermal zone/cooling device registration.
- Integration role: this is the driver’s thermal policy layer. It can directly influence station behavior (`iwl_mvm_tx_protection()`), rate/SMPS behavior, TX backoff, and cTDP power budgeting.
- Risks: behavior differs sharply depending on “thermal throttling in FW” support and firmware command version. CT Kill exit for non-FW TT temporarily restarts enough driver state to read temperature, so recovery sequencing is delicate.
- Study notes: split the file mentally into four parts: notification parsing, policy engine (`iwl_mvm_tt_handler()`), temperature command plumbing, and `CONFIG_THERMAL` registration helpers. The default thermal thresholds are embedded here and are part of observable runtime policy.
