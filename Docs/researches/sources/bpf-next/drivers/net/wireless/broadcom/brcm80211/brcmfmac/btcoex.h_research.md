# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/btcoex.h

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/btcoex.h`
- Purpose: public BT coexistence control API.
- Important symbols: `enum brcmf_btcoex_mode` and attach/detach/set-mode prototypes.
- Dependencies/integration: included by cfg80211/core code driving coexistence around critical protocol windows.
- Risks: semantic naming is slightly counterintuitive here: `BRCMF_BTCOEX_DISABLED` is used to start the DHCP handling path in `btcoex.c`.
- Study notes: read this together with `brcmf_btcoex_set_mode()` to avoid misreading the enum names.
