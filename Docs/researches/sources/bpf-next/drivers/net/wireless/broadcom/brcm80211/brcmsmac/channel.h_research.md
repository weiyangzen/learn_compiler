# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/channel.h

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/channel.h`
- Purpose: public API/constants for channel management and tx-power/regulatory control.
- Important symbols/config: `BRCMS_TXPWR_DB_FACTOR`, locale/regulatory flag bits, and prototypes for attach/detach, chanspec validation, tx-power limit generation, channel application, and regdomain init.
- Dependencies/integration: used by main driver/channel consumers.
- Risks: tx-power flag constants are policy-significant and need to stay aligned with implementation expectations.
- Study notes: thin interface over the larger `channel.c` policy engine.
