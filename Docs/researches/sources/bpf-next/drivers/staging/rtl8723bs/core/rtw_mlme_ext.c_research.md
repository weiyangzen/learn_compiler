# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_mlme_ext.c

Source group: `group-003344-b6705b39ff7c`
Grouped report: `Docs/researches/groups/group-003344-b6705b39ff7c_research.md`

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
