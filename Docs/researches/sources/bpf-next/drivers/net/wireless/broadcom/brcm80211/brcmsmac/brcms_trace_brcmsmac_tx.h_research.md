# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_brcmsmac_tx.h

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_brcmsmac_tx.h`
- Purpose: declares tracepoints for TX descriptors, TX status, and AMPDU session summaries under trace system `brcmsmac_tx`.
- Important symbols/config: `brcms_txdesc` copies a dynamic byte array of the descriptor, `brcms_txstatus` records core TX status fields, `brcms_ampdu_session` records aggregate sizing.
- Dependencies/integration: called from AMPDU/TX paths; descriptor snapshots depend on the `d11txh` binary layout.
- Risks: copying raw TX headers into trace buffers can be high-volume and format-sensitive.
- Study notes: useful instrumentation when correlating software aggregation decisions with hardware TX outcomes.
