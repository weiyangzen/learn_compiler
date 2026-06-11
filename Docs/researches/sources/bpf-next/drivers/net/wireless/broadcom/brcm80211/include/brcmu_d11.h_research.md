# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcmu_d11.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcmu_d11.h`
- Purpose: shared definition of Broadcom D11 channel-specification formats and generic channel translation structs.
- Key symbols: D11N/D11AC chanspec masks and values, `enum brcmu_chan_bw`, `enum brcmu_chan_sb`, `struct brcmu_chan`, `struct brcmu_d11inf`, and `brcmu_d11_attach()`.
- Dependencies/integration: paired directly with `brcmutil/d11.c`; used wherever firmware-facing chanspec packing/unpacking is needed.
- Risks/study notes: `BRCMU_CHAN_SB_NONE` is `-1` in the enum, so code must treat sideband carefully before packing; the bit layout is firmware-ABI-critical.
