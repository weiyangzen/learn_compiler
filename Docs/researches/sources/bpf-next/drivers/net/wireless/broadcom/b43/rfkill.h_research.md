# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/rfkill.h

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/rfkill.h`
- Purpose: small declaration header for the rfkill support entry points.
- Important symbols: `b43_rfkill_poll()` and `b43_is_hw_radio_enabled()`.
- Dependencies: only forward declarations for `struct ieee80211_hw` and `struct b43_wldev`.
- Integration role: keeps rfkill consumers decoupled from implementation details and avoids pulling `b43.h` everywhere.
- Risks: none in the header itself; semantics depend entirely on `rfkill.c`.
- Study notes: the narrow interface suggests the rest of the driver treats rfkill as a side feature rather than a large subsystem.
