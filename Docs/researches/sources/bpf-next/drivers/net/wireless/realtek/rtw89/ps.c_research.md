# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/ps.c

Source group: `group-002898-d488f651b9f5`
Grouped report: `Docs/researches/groups/group-002898-d488f651b9f5_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/ps.c`
Purpose: power-save and P2P NOA implementation for `rtw89`. It manages leisure power save (LPS), idle power save (IPS), low-power HCI transitions, firmware leave/enter checks, coexistence-triggered exits, and P2P notice-of-absence scheduling.

Important symbols/configuration:
- `rtw89_fw_receive_lps_h2c_check()` validates firmware acknowledgement for leave-LPS H2C via C2H register polling when feature `LPS_DACK_BY_C2H_REG` exists; failures increment `ps_hang_cnt` and can trigger SER after `RTW89_PS_HANG_MAX_CNT`.
- `rtw89_fw_leave_lps_check()` polls `mac->ps_status` until the target MACID’s power-enable bits clear; timeout also feeds the hang counter/SER path.
- `rtw89_ps_power_mode_change_with_hci()` is the careful host-interface transition path: stop queues, flush TX work, pause HCI, switch MAC/HCI mode, resume, then schedule NAPI on exit.
- `__rtw89_enter_ps_mode()` / `__rtw89_leave_ps_mode()` gate low-power mode by `rtwdev->ps_mode` and `RTW89_FLAG_LOW_POWER_MODE`.
- LPS entry/exit is per-link: `__rtw89_enter_lps_link()` sends firmware LPS parameters and optional beacon-tracking power level; `__rtw89_leave_lps()` sends active-mode params, validates firmware/hardware acknowledgement, restores coexistence radio state, and runs digital power compensation.
- `rtw89_enter_lps()` sets `RTW89_FLAG_LEISURE_PS`, programs all links, sends RF/ch-info/ML info H2Cs depending on firmware feature support, then may enter host PS mode unless P2P client role forbids it.
- `rtw89_leave_lps()` clears leisure PS, exits host PS mode, reinitializes PHY DM, leaves LPS for eligible links, and re-enables TRX protect.
- IPS is coarser: `rtw89_enter_ips()` sets inactive-PS flag, de-inits all VIF links, and stops core; `rtw89_leave_ips()` restarts core, reapplies channel, reinits VIF links, and clears the flag.
- P2P support includes NOA teardown/update via firmware H2Cs, NOA IE builder helpers (`renew`, `append`, `fetch`), and “NOA once” delayed-work logic that tracks a single finite absence window via TSF math and toggles beacon filtering.

Dependencies:
- Includes channel/coex/core/debug/fw/mac/phy/ps/reg/ser/util headers.
- Depends on firmware feature flags/H2C-C2H helpers, MAC power-state registers, SER notification, ieee80211 queue control, NAPI, wiphy delayed work, TSF reads, and VIF/link iterators/macros.

Integration role:
- Bridges mac80211 power-save state, Realtek firmware control messages, hardware MAC power gating, coexistence policy, and PHY reinitialization.
- `rtw89_recalc_lps()` acts as policy logic: LPS is only enabled for exactly one station-mode VIF with `vif->cfg.ps`, and is disabled in MCC entity mode.

Risks:
- Error handling is asymmetric: some firmware/HW check failures only log and increment hang counters; callers of `__rtw89_leave_lps()` ignore return values because helpers are `void`/internal.
- Concurrency is delicate around flags, workqueues, and RCU dereferences; most public transitions require `lockdep_assert_wiphy`.
- NOA-once TSF calculations clamp to `UINT_MAX` jiffies-convertible delays; very large or malformed descriptors fall back to immediate disable/reset behavior.
- `rtw89_recalc_lps()` disables LPS whenever any non-station VIF exists, which is simple but restrictive.

Study notes:
- Separate three layers when reading: host-interface power mode, per-link firmware LPS, and full device IPS.
- The P2P NOA code is split between firmware programming (`rtw89_fw_h2c_p2p_act`) and local beacon-filter timing via delayed work.
