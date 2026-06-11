# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/ps.h

Source group: `group-002898-d488f651b9f5`
Grouped report: `Docs/researches/groups/group-002898-d488f651b9f5_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/ps.h`
Purpose: public header for the power-save subsystem, exposing LPS/IPS/P2P power-save entry points and two tiny helpers that key IPS off mac80211 hardware idle flags.

Important symbols/configuration:
- Declares LPS/IPS transitions: `rtw89_enter_lps()`, `rtw89_leave_lps()`, `__rtw89_enter_ps_mode()`, `__rtw89_leave_ps_mode()`, `rtw89_enter_ips()`, `rtw89_leave_ips()`.
- Declares coexistence/P2P helpers: `rtw89_set_coex_ctrl_lps()`, `rtw89_process_p2p_ps()`, `rtw89_p2p_disable_all_noa()`, NOA IE builder APIs, and NOA-once lifecycle/recalc helpers.
- Inline `rtw89_leave_ips_by_hwflags()` and `rtw89_enter_ips_by_hwflags()` use `hw->conf.flags & IEEE80211_CONF_IDLE`; entry is suppressed while `rtwdev->scanning` is true.

Dependencies:
- Uses `rtw89_dev`, `rtw89_vif`, `rtw89_vif_link`, `ieee80211_bss_conf`, and `ieee80211_hw` from included headers elsewhere.
- Tied to mac80211 idle-state semantics via `IEEE80211_CONF_IDLE`.

Integration role:
- Small contract layer consumed by the rest of the driver; exposes only control-flow hooks, not state structures.
- The inline helpers let call sites centralize the “idle but not scanning” IPS policy without duplicating checks.

Risks:
- Public API exposes internal-style functions (`__rtw89_*ps_mode`) alongside higher-level ones; callers need discipline about lock/context requirements, which are not documented here.
- Header carries no comments about required locking or allowed call contexts.

Study notes:
- Use this file as the index for PS functionality, then map each declaration to `ps.c` for behavior.
- The two inline helpers show the intended default policy boundary for idle power save.
