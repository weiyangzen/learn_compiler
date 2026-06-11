# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/xtlv.h

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/xtlv.h`
- Purpose: public definition of the XTLV record layout and option flags.
- Important symbols/config: `struct brcmf_xtlv`, `enum brcmf_xtlv_option`, and prototypes for size/header packing helpers.
- Dependencies/integration: consumed by callers building firmware TLV buffers.
- Risks: `struct brcmf_xtlv` is nominal only; actual header width is option-dependent, so callers must not treat the struct as fixed wire layout in all cases.
- Study notes: read together with `xtlv.c` because the option semantics are implemented there.
