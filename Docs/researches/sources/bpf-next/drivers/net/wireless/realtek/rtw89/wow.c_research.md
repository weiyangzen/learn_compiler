# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/wow.c

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/wow.c`
- Purpose: implements WoWLAN suspend/resume, wake-pattern programming, key/PN synchronization, GTK rekey handling, PNO offload, and firmware swap between normal and WoW images.
- Important symbols: `rtw89_wow_suspend()`, `rtw89_wow_resume()`, `rtw89_wow_enable()/disable()`, `rtw89_wow_fw_start()/stop()`, `rtw89_wow_swap_fw()`, pattern helpers, AOAC report retrieval/update helpers, and PN/IV conversion routines.
- Key logic: `_pn_to_iv()`/`_iv_to_pn()` and their RX/TX wrappers bridge mac80211 key sequence state with firmware IV formats for TKIP/CCMP/GCMP/PMF; `rtw89_wow_construct_key_info()` packages this into WoW key material.
- Dependencies: deep coupling to firmware H2C/C2H APIs, CAM programming, mac power-save helpers, mac80211 GTK rekey APIs, HCI control hooks, general packet offload, scan offload, and chip-specific MAC ops.
- Integration role: orchestrates the full WoW transition sequence: choose a suitable station/no-link vif, collect wakeup settings and patterns, optionally swap firmware, configure firmware wake logic, move device into/from PS, and restore RX/TX/key state on resume.
- Risks: many steps are order-sensitive, especially around disabling/enabling TRX, swapping firmware, reading AOAC report before RX is live, and synchronizing GTK/IGTK state. Pattern translation from Ethernet masks to hardware 802.11/LLC-relative matching is nontrivial and easy to misunderstand.
- Study notes: the file naturally splits into three areas: crypto/key synchronization, pattern/wakeup setup, and suspend/resume orchestration. The PNO path is distinct from the connected WoW path.
