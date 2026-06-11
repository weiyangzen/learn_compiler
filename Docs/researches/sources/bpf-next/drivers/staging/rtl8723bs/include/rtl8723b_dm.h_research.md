# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_dm.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_dm.h`
- Purpose/role: dynamic-mechanism/ODM entry points for 8723B. It exposes DM private init plus normal/LPS watchdog functions.
- Risks/study: small surface area, but it plugs into periodic link/radio adaptation paths. Changes should be correlated with power-save and MLME timers, since DM has explicit in-LPS variants.
