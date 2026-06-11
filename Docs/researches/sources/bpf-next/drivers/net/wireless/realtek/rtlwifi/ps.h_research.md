# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/ps.h

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/ps.h`
- Purpose: public declarations for rtlwifi power-save helpers.
- Important symbols/configuration: `MAX_SW_LPS_SLEEP_INTV` and prototypes for IPS/LPS/SW-LPS/P2P PS entry points and work callbacks.
- Dependencies: workqueue types and `struct ieee80211_hw`.
- Integration role: common header used by core, PCI transport, and chip code that needs to trigger or react to power-state changes.
- Risks: header exposes many entry points, but sequencing rules live in `ps.c`, not here.
- Study notes: use this as a map of the PS subsystem surface area before reading the implementation.
