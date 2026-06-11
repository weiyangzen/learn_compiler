# Research: sources/bpf-next/net/dsa/tag_yt921x.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_yt921x.c`
Purpose: Motorcomm YT921x extended CPU-port tagger using an 8-byte header carrying VLAN, port, priority, and reason-code state.

Important symbols/configuration: ethertype `ETH_P_YT921X`; TX fills tag words with forward code, enabled code bit, skb priority, and destination port mask. RX validates ethertype and port-valid bit, extracts source port and priority, then interprets reason code to decide whether to set offload mark (`FORWARD`, `PORT_COPY`, `FDB_COPY`) or leave the packet for software forwarding (`UNK_UCAST`, `UNK_MCAST`).

Dependencies/integration: standard DSA etype-header helpers and `dsa_conduit_find_user()`.

Risks: comment explicitly says the code set is incomplete/partly unknown; hardware does not distinguish TRAP vs COPY for some actions, so switch-driver configuration must avoid COPY when software switching is required.

Study notes: good example of a tagger exposing partial reverse-engineering status directly in code comments.
