# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/antsel.h

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/antsel.h`
- Purpose: public API for the antenna selection subsystem.
- Important symbols/config: attach/detach/init plus helpers to derive antenna configs and decode selected antenna IDs.
- Dependencies/integration: used by transmit/rate code and initialization paths.
- Risks: opaque `antsel_info` lifetime is managed externally; caller must not use before attach/init.
- Study notes: intentionally narrow surface around a more table-driven implementation.
