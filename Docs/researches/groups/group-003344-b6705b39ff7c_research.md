## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_mlme_ext.c`
Core 802.11 MLME implementation for the RTL8723BS staging driver. It owns management-frame RX dispatch, join/auth/assoc state transitions, AP/IBSS beaconing, scanning, channel-plan initialization, action-frame handling, and the command/event bridge between interrupt/tasklet context and driver worker threads.

Key symbols and configuration:
- `mlme_sta_tbl` and `OnAction_tbl` are the top-level dispatch tables for management subtypes and action categories.
- OUI constants (`RTW_WPA_OUI`, `WMM_OUI`, `WPS_OUI`, `P2P_OUI`, `WFD_OUI`) drive IE parsing/composition.
- `RTW_ChannelPlan2G`, `RTW_ChannelPlanMap`, `RTW_CHANNEL_PLAN_MAP_REALTEK_DEFINE` encode regulatory/channel-plan behavior used by `init_channel_set()` and `set_chplan_hdl()`.
- `init_mlme_ext_priv*()`, `init_channel_list()`, `init_hw_mlme_ext()` establish runtime defaults such as rates, MCS set, channel/bandwidth, timers, and P2P regulatory classes.
- RX state machine lives in `mgt_dispatcher()` plus handlers such as `OnBeacon()`, `OnAuth()`, `OnAssocReq()`, `OnAssocRsp()`, `OnDeAuth()`, `OnDisassoc()`, `OnAction_*()`.
- TX builders such as `issue_beacon()`, `issue_probereq*()`, `issue_auth()`, `issue_assocreq()`, `issue_asocrsp()`, `issue_nulldata*()`, `issue_deauth*()`, `issue_action_*()` construct raw 802.11 management/control frames over `xmit_frame`/`xmit_buf`.
- Command/event plumbing is explicit: `report_*()` allocates `cmd_obj` + `C2HEvent_Header`, while handlers like `join_cmd_hdl()`, `sitesurvey_cmd_hdl()`, `setkey_hdl()`, `mlme_evt_hdl()` are the firmware/driver command entrypoints.

Dependencies and integration role:
- Deeply coupled to `adapter`, `mlme_priv`, `mlme_ext_priv`, `sta_priv`, `security_priv`, `xmit_priv`, HAL hooks (`rtw_hal_*`, `SetHwReg8723BS`, `set_channel_bwmode`), cfg80211 (`rtw_cfg80211_rx_action`), BT coexistence (`hal_btcoex_*`), and timer/cmd subsystems.
- Sits between raw 802.11 RX/TX paths and higher-level connection management: `rtw_recv.c` validates/forwards management frames here, while MLME events feed back into command callbacks and station state updates.
- Maintains both software state (`pmlmeinfo->state`, per-STA auth/assoc bits, BA state, scan state) and hardware state (MSR, BSSID, beacon interval, CAM, RPWM-like join/disconnect hwregs).

Risks and sharp edges:
- Many paths mix state mutation, frame parsing, and hardware side effects; ordering matters. Examples: `OnBeacon()` can transition AUTH_NULL to active auth, `join_cmd_hdl()` mutates HT/bandwidth state before `start_clnt_join()`.
- Parsing is largely manual and length-sensitive; there are local fixes for malformed IEs (`OnBeacon()` ESR length workaround), but many pointer/length operations remain brittle.
- Some logic is surprising or possibly error-prone from local reading alone:
  - `rtw_ch_set_search_ch()` ends with `if (i >= ch_set[i].ChannelNum) return -1;`, which compares index against channel number rather than a count/sentinel test.
  - `OnProbeReq()` has `is_valid_p2p_probereq` fixed to `false` in visible code, so P2P-specific path is inert here.
  - `issue_beacon()` returns early on oversize after releasing the lock, but the allocated mgmt frame is not obviously freed in that branch.
  - `recv_func_posthandle()` increments `rx_drop` on every path through `_recv_data_drop`, including successful delivery.
- Concurrency is nontrivial: timers, spinlocks, mutex-like serialization in xmit ack flow, and command-queue deferral all interact. Some handlers explicitly require process context or avoid interrupt context.

Study notes:
- Read this file as three layers: initialization/channel-plan setup, RX state machine, then TX frame constructors and command/event handlers.
- The connection flow is: `join_cmd_hdl()` -> `start_clnt_join()` -> `OnBeacon()` -> `start_clnt_auth()` -> `OnAuthClient()` -> `start_clnt_assoc()` -> `OnAssocRsp()` -> `report_join_res()` -> `mlmeext_joinbss_event_callback()`.
- For AP mode, the mirror path is `OnAuth()` -> `OnAssocReq()` -> `issue_asocrsp()` -> `report_add_sta_event()`.
- For ABI/binary-tooling relevance, the raw 802.11 frame layout code, CAM programming (`setkey_hdl`, `set_stakey_hdl`), action/BA encoding, and command/event structure packing are the most important surfaces.

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_pwrctrl.c`
Driver power-management core for inactive power save (IPS), leisure power save (LPS), firmware power-state negotiation (`rpwm`/`cpwm`), and task-aliveness accounting. It decides when the NIC can power down, how to wake it for traffic or management work, and how to coordinate with suspend and BT coexistence.

Key symbols and configuration:
- IPS entry/exit is split into locked wrappers `ips_enter()` / `ips_leave()` and core helpers `_ips_enter()` / `_ips_leave()`.
- `rtw_pwr_unassociated_idle()` is the central predicate for IPS eligibility; it checks association/linking/AP/IBSS state, buddy adapter state, IPS deny window, and outstanding xmit buffers.
- `rtw_ps_processor()` is the watchdog-style periodic evaluator for IPS only; comment explicitly excludes LPS handling.
- `rtw_set_rpwm()` is the critical firmware power-state writer. It builds the RPWM byte with toggle/ack bits, pushes it via `HW_VAR_SET_RPWM`, and may poll CPWM or arm `pwr_rpwm_timer`.
- `PS_RDY_CHECK()` gates LPS by recent delay window, current MLME mode, scan denial, 802.1X group-key readiness, and cfg80211 power-management settings.
- `rtw_set_ps_mode()`, `LPS_Enter()`, `LPS_Leave()`, `LeaveAllPowerSaveMode*()` are the main public LPS control points.
- Task/alive accounting is done with `register_task_alive()` / `unregister_task_alive()` plus wrappers for generic, TX, and CMD contexts.
- Initialization in `rtw_init_pwrctrl_priv()` wires work items and timers for CPWM fallback and periodic power-state checks.

Dependencies and integration role:
- Depends on `pwrctrl_priv`, `mlme_priv`, `xmit_priv`, buddy adapter support, HAL hwregs, BT coexistence hooks, cfg80211 power-management policy, and workqueue/timer infrastructure.
- Integrates with TX/RX/command threads by forcing firmware wake (`rtw_register_*_alive`) before activity and allowing downshift afterward (`rtw_unregister_*_alive`).
- Serves as the bridge between MLME/link state and hardware/firmware power state; code in RX/TX and MLME paths calls into this file to leave low-power mode before critical work.

Risks and sharp edges:
- Several decisions depend on timing windows and mutable global state (`ips_deny_time`, `DelayLPSLastTimeStamp`, `LpsIdleCount`, `bInSuspend`), so races or stale flags can strand the device in the wrong power state.
- `traffic_check_for_leave_lps()` uses static `start_time`/`xmit_cnt`, which are function-global rather than per-adapter.
- `_rtw_pwr_wakeup()` busy-waits with `mdelay()` for `ps_processing` and suspend transitions; latency and lock ordering matter here.
- RPWM/CPWM recovery is defensive but fragile: `rtw_set_rpwm()` polls, `pwr_rpwm_timeout_handler()` schedules retry work, and `rpwmtimeout_workitem_callback()` contains a magic register check at `0x100`.
- BT coexistence heavily influences behavior. Many branches short-circuit or force different target PS levels when BT controls LPS.

Study notes:
- Follow the three distinct power domains separately: IPS for fully idle/unassociated radio-off, LPS for associated firmware-managed low power, and task-alive bookkeeping for temporary wakeups during active work.
- The control loop is: periodic timer -> `rtw_ps_cmd()`/`rtw_ps_processor()` for IPS, while LPS is driven more by link/traffic hooks and explicit leave requests.
- `rtw_set_ps_mode()` and `rtw_set_rpwm()` are the most important functions for understanding firmware interaction and should be read together.
- For binary-facing behavior, hwreg writes (`HW_VAR_SET_RPWM`, `HW_VAR_H2C_FW_PWRMODE`, `HW_VAR_CPWM`, `HW_VAR_FWLPS_RF_ON`) are the critical ABI surface.

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_recv.c`
Receive-path core for frame-object lifecycle, 802.11 validation/classification, decryption/MIC checking, fragmentation reassembly, AMSDU/A-MPDU handling, AP power-save interactions, and final skb indication to the network stack.

Key symbols and configuration:
- `_rtw_init_recv_priv()` allocates and aligns the `recv_frame` pool, initializes queues, starts HAL RX support, and arms periodic signal-stat sampling.
- Queue primitives (`rtw_alloc_recvframe`, `rtw_free_recvframe`, `rtw_enqueue_recvframe`, `rtw_dequeue_recvbuf`, `rtw_free_uc_swdec_pending_queue`) underpin the whole RX pipeline.
- Security path is split across `decryptor()`, `recvframe_chkmic()`, `portctrl()`, and `validate_80211w_mgmt()`.
- Frame classification is done in `validate_recv_frame()`, with subtype-specific helpers:
  - `validate_recv_mgnt_frame()`
  - `validate_recv_ctrl_frame()`
  - `validate_recv_data_frame()`
  - per-direction data checks `sta2sta_data_frame()`, `ap2sta_data_frame()`, `sta2ap_data_frame()`
- Fragment and reorder support:
  - `recvframe_chk_defrag()` / `recvframe_defrag()`
  - `recv_reorder_ctrl` helpers `check_indicate_seq()`, `enqueue_reorder_recvframe()`, `recv_indicatepkts_in_order()`, `recv_indicatepkt_reorder()`
- Payload conversion and indication:
  - `wlanhdr_to_ethhdr()` decapsulates 802.11 + LLC/SNAP into Ethernet.
  - `amsdu_to_msdu()` and `rtw_alloc_msdu_pkt()` split A-MSDU aggregates.
  - `rtw_recv_indicate_pkt()` and `rtw_recv_indicatepkt()` hand packets to either AP forwarding or the kernel stack.
- `rtw_signal_stat_timer_hdl()` computes smoothed signal strength/quality from sampled RX metadata.

Dependencies and integration role:
- Tightly integrated with `sta_info`/`sta_priv`, `security_priv`, `mlme_priv`, MLME dispatch (`mgt_dispatcher()` from `rtw_mlme_ext.c`), HAL RX metadata, skb allocation, cfg80211 MIC reporting, and transmit-side buffered-delivery helpers for AP power save.
- Acts as the first substantial software stage after hardware RX descriptor parsing: it authenticates packet context, updates per-station statistics, handles crypto/802.11e/11n/11w policy, and converts frames into Linux network packets.

Risks and sharp edges:
- RX processing is stateful and queue-heavy; mistakes in list ownership or `precv_frame->u.hdr.pkt` lifetime are easy to introduce.
- `recv_func_posthandle()` appears to increment `rx_drop` unconditionally via the `_recv_data_drop` label, even after successful processing.
- Defrag/reorder code assumes careful sequence handling; duplicates and window movement are manual and sensitive to wraparound behavior.
- TKIP/WPA paths have deferred software-decrypt handling via `uc_swdec_pending_queue`, which can interact poorly with frame-pool pressure.
- 802.11w validation includes frame rewriting after decryption for protected management frames; that is subtle and easy to break.
- AP power-save logic in `validate_recv_ctrl_frame()`, `process_pwrbit_data()`, and `process_wmmps_data()` couples RX control/data frames directly to TX queue release and TIM updates.

Study notes:
- Read the file as a pipeline: pool/queue setup -> frame validation -> decrypt/defrag/port control -> reorder/decapsulation -> indication.
- The main RX path is `rtw_recv_entry()` -> `recv_func()` -> `recv_func_prehandle()` -> `recv_func_posthandle()`.
- For data frames, the most important boundary is between 802.11 validation (`validate_recv_data_frame`) and payload conversion (`wlanhdr_to_ethhdr` / `amsdu_to_msdu`).
- For integration with MLME research, note that management frames are counted here but handed off to `mgt_dispatcher()` for actual state-machine handling.
