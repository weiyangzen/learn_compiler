# Research: sources/bpf-next/include/net/x25device.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/x25device.h`

- Purpose: tiny helper for translating received X.25 device frames into skb metadata.
- Important symbols/configuration: `x25_type_trans()` sets `skb->dev`, resets MAC header, marks packet as `PACKET_HOST`, returns `htons(ETH_P_X25)`.
- Dependencies: `sk_buff`, net_device, X.25 Ethertype definitions.
- Integration role: receive-path adapter similar to other `type_trans` helpers.
- Risks/study notes: assumes all such frames are host packets and does not inspect payload.
