# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/util.h

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/util.h`
- Purpose: small shared helpers and bitfield definitions used across `rtw89`.
- Important symbols: PN masks (`RTW89_KEY_PN_*`), interface-iteration macros, `rtw89_rtwvif_in_list()`, signed division helpers, `ether_addr_copy_mask()`, `ccmp_hdr2pn()`, and the exported dB conversion prototypes.
- Dependencies: `core.h` for driver types/macros and mac80211 helpers for vif iteration.
- Integration role: provides common utility glue for list-safe vif handling, encryption PN extraction, and small math helpers.
- Risks: comments note subtle signed-division behavior; callers should respect the documented divisor limit for `s32_div_u32_round_down()`.
- Study notes: `rtw89_for_each_rtwvif` explicitly assumes the `wiphy` mutex is held, which matters for code paths like SAR/WoW iteration.
