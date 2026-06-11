# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/efuse.h

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/efuse.h`
- Purpose: efuse constants, small data structures, and public function declarations.
- Important symbols/configuration: map selectors `EFUSE_INIT_MAP` / `EFUSE_MODIFY_MAP`; packet state flags `PG_STATE_*`; retry threshold `EFUSE_REPEAT_THRESHOLD_`; `struct pgpkt_struct`; `enum efuse_data_item`; firmware write helper declarations.
- Dependencies: `struct ieee80211_hw`, `struct rtl_priv`, and shared voltage definitions used by efuse power control.
- Integration role: shared interface for chip code that reads hardware configuration or uses firmware download helpers.
- Risks: state flags are bitmasks reused in custom state machines, so call-path assumptions matter.
- Study notes: pair with `efuse.c`; most ABI-relevant items are the shadow-map APIs and `rtl_get_hwinfo()`.
