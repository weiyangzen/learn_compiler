# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/wow.h

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/wow.h`
- Purpose: WoWLAN-related constants, small structs, inline helpers, and public suspend/resume entry points.
- Important symbols: TKIP/IGTK PN masks, `enum rtw89_wake_reason`, `enum rtw89_fw_alg`, RSN IE parsing structs, `struct rtw89_cipher_info`, `struct rtw89_set_key_info_iter_data`, `rtw89_wow_get_sec_hdr_len()`, and `rtw89_wow_parse_akm()`.
- Configuration: most functionality is behind `#ifdef CONFIG_PM`; without PM enabled the parse helper becomes a no-op and suspend/resume APIs are absent.
- Dependencies: relies on `rtw89_dev->wow` state and chip ID checks; implementation lives in `wow.c`.
- Integration role: lightweight interface layer between the core driver and WoW-specific code, with a few protocol-format definitions used during key handling.
- Risks: `rtw89_wow_get_sec_hdr_len()` hardcodes special handling to specific chip families and selected firmware algorithms.
- Study notes: the packed `rtw89_rsn_ie` definition matters for `__rtw89_wow_parse_akm()`; this header is mostly protocol constants plus PM-gated entry points.
