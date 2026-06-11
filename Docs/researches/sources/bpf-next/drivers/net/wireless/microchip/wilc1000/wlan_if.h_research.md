# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/wlan_if.h

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/wlan_if.h`
- Purpose: protocol-facing definitions for WILC firmware configuration, including WID IDs, auth/power/scan enums, and bus acquire/release enums.
- Important symbols: large `enum` of WIDs, `enum wid_type`, `struct wid`, security/auth enums, `enum bus_acquire`, `enum bus_release`, `WILC_MAX_ASSOC_RESP_FRAME_SIZE`.
- Dependencies/integration: shared between config encoder/decoder and higher-level cfg80211 code; maps Linux-side operations onto firmware command IDs.
- Risks/study notes: this is firmware ABI surface, so numeric values are compatibility-critical; several comments document expected firmware semantics and are likely more authoritative than surrounding code.
