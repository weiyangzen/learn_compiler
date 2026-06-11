# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/wow.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/wow.c`
- Purpose: Wake-on-WLAN orchestration for rtw88, spanning wake-reason reporting, pattern CAM programming, WOW firmware mode entry/exit, reserved-page swaps, security/type propagation, and power-save transitions.
- Important symbols: wake-reason reporter `rtw_wow_show_wakeup_reason()`, pattern CAM writers and CRC generator, firmware start/stop and swap helpers, power-save entry/leave helpers, `rtw_wow_suspend()`, and `rtw_wow_resume()`.
- Dependencies: firmware command layer, reserved-page management, key iteration, coexistence with HCI setup/start/stop, RX DMA/BB control registers, cfg80211 WOWLAN structures, and common iterator helpers.
- Integration role: coordinates the transition between normal firmware/runtime operation and low-power WOW firmware handling for either linked STA mode or no-link PNO mode.
- Risks: current pattern-match reporting does not preserve firmware pattern index; WOW only supports one STA vif, selected by iteration order. Multiple paths assume `wow_vif` is valid once wakeups are set.
- Study notes: the sequence is `set wakeups -> leave normal PS -> swap WOW FW -> program reserved pages/patterns -> start WOW`; resume does the reverse with explicit wake-reason reporting.
