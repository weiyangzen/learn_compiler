# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ampdu.h

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ampdu.h`
- Purpose: public declarations for the AMPDU subsystem plus the per-aggregate session object.
- Important symbols/config: `struct brcms_ampdu_session` tracks queued frames, byte limits, and DMA length; prototypes expose session operations and attach/detach/status helpers.
- Dependencies/integration: used by transmit path code that wants to accumulate packets before handing them to hardware.
- Risks: `max_ampdu_len`/`max_ampdu_frames` are only valid after the first frame seeds session parameters.
- Study notes: this header surfaces the reusable part of a much larger internal AMPDU implementation.
