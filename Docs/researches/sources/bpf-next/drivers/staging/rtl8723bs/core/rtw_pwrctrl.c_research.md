# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_pwrctrl.c

Source group: `group-003344-b6705b39ff7c`
Grouped report: `Docs/researches/groups/group-003344-b6705b39ff7c_research.md`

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
