# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pno.h

Source group: `group-002786-fb9130f7c6bd`
Grouped report: `Docs/researches/groups/group-002786-fb9130f7c6bd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pno.h`
- Purpose: public interface for PNO support.
- Important symbols/configuration: exports start/stop APIs, attach/detach lifecycle, wiphy capability setup, and helpers to map firmware bucket indices/results back to request IDs and bucket bitmaps. Constants define scheduler bounds such as `BRCMF_PNO_MAX_PFN_COUNT` and min/max scan periods.
- Integration role: consumed by cfg80211/core code that does not need the internal `struct brcmf_pno_info` layout.
- Dependencies: forward declarations for `struct brcmf_if`, `struct brcmf_cfg80211_info`, `struct wiphy`, and firmware network info structures.
- Risks: interface is narrow; callers must respect attach/detach ordering because the concrete state object is opaque here.
- Study notes: this header defines the external contract; implementation details like bucket packing and mutexing live entirely in `pno.c`.
