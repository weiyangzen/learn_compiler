# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/vendor.h

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/vendor.h`
- Purpose: defines the vendor command IDs, nl80211 attributes, and request header format used by `vendor.c`.
- Important symbols/config: `BROADCOM_OUI`, `enum brcmf_vndr_cmds`, `enum brcmf_nlattrs`, and `struct brcmf_vndr_dcmd_hdr`.
- Dependencies/integration: consumed by cfg80211 vendor command registration and reply encoding.
- Risks: `magic` is documented but not validated in the visible handler, so it is protocol surface without visible enforcement here.
- Study notes: the `offset` field is central to how input payload is embedded after the fixed header.
