# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/feature.h

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/feature.h`
- Purpose: canonical internal feature/quirk enumeration and query API.
- Important symbols: `BRCMF_FEAT_LIST` and `BRCMF_QUIRK_LIST` macro tables expand into enums and debug name tables; query helpers are `brcmf_feat_is_enabled()` and `brcmf_feat_is_quirk_enabled()`.
- Dependencies: included widely by code that needs runtime feature checks.
- Integration role: provides a stable index space for feature bits carried in `struct brcmf_pub`.
- Risks/study notes: feature list order is ABI-like within the driver because bit positions derive directly from the macro expansion order.
