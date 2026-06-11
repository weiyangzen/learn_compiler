# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/wow.h

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/wow.h`
- Purpose: WOWLAN enums, small helper structs, inline state predicates, and public suspend/resume declarations.
- Important symbols: `enum rtw_wow_pattern_type`, `enum rtw_wake_reason`, key/media iterator data structs, and inline `rtw_wow_mgd_linked()` / `rtw_wow_no_link()`.
- Dependencies: `struct rtw_dev`, `struct rtw_vif`, and network-type values from common headers.
- Integration role: shared contract for WOW implementation and callers.
- Risks/study notes: the inline helpers dereference `rtwdev->wow.wow_vif` unconditionally, so callers must ensure it is set first.
