# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_ps.c

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_ps.c`
- Purpose: small power-save state machine around firmware sleep/wake requests.
- Important symbols/config: `str_psstate()`, `rsi_default_ps_params()`, `rsi_enable_ps()`, `rsi_disable_ps()`, `rsi_conf_uapsd()`, `rsi_handle_ps_confirm()`, and the internal state transition helper `rsi_modify_ps_state()`.
- Integration role: called from mac80211 config paths and WoW/coex flows; emits PS requests through `rsi_send_ps_request()` and updates `adapter->ps_state` only when firmware confirms.
- Dependencies: depends on `struct rsi_ps_info` and `enum ps_state` from `rsi_ps.h`, shared adapter state from `rsi_main.h`, and request emission in `rsi_91x_mgmt.c`.
- Risks: state transitions are strict and single-threaded by assumption; unexpected confirm ordering or lost confirms leave PS stuck in transitional states. `rsi_conf_uapsd()` toggles PS off then back on, so failures mid-sequence could desynchronize host vs firmware PS state.
- Study notes: this file is intentionally narrow; pair it with `rsi_send_ps_request()` in `rsi_91x_mgmt.c` and the mac80211 `IEEE80211_CONF_CHANGE_PS` handling.
