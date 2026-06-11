# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/vops.h

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/vops.h`
- Purpose: small declaration wrapper for the Cypress vendor ops table.
- Important symbols: `extern const struct brcmf_fwvid_ops brcmf_cyw_ops;` and convenience macro `CYW_VOPS`.
- Dependencies: consumed by the vendor module and any code selecting vendor ops.
- Integration role: keeps vendor ops declaration centralized and lightweight.
- Risks/study notes: no local include of the `brcmf_fwvid_ops` definition, so include ordering matters.
