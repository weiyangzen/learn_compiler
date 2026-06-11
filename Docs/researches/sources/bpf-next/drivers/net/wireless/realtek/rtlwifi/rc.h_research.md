# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rc.h

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rc.h`
- Purpose: small header for the rtlwifi rate-control module.
- Important symbols/configuration: max rate indices for B/G/A/N/AC modes, `struct rtl_rate_priv`, and register/unregister prototypes.
- Dependencies: none beyond shared kernel types in consumers.
- Integration role: minimal public surface for module init/teardown and shared constants used by `rc.c`.
- Risks: indices are hard-coded to mac80211 numbering assumptions.
- Study notes: this header is mostly lookup constants; the real behavior is all in `rc.c`.
