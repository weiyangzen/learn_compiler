# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/peer.h

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/peer.h`
- Purpose: exposes peer lifecycle and link-station hash helpers to the rest of ath12k.
- Important symbols/config: exported peer CRUD functions, MLO link-peer delete helper, ML peer-ID allocator, and link-station rhashtable helpers.
- Dependencies/integration/risk notes: depends on `dp_peer.h`; this header shows the public ownership split: DP owns low-level peer map/unassign functions, while this file owns WMI-driven peer lifecycle and station-address indexing.
