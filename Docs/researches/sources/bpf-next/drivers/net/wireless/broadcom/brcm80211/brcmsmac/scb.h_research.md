# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/scb.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/scb.h`
- Purpose: defines the station control block and AMPDU per-station/per-TID state.
- Key symbols: `SCB_*` capability flags, `SCB_MAGIC`, `struct scb_ampdu_tid_ini` with per-sequence retry counters, `struct scb_ampdu`, and `struct scb` with duplicate tracking (`seqctl`) and software TX sequence numbers (`seqnum`).
- Dependencies/integration: depends on 802.1D priority count (`NUMPRIO`) from `defs.h`; used by transmission/aggregation code to keep peer-local state.
- Risks/study notes: this is state-only, not behavior; fixed-size AMPDU arrays imply static memory cost per peer and no runtime resizing; `magic` suggests runtime validation elsewhere.
