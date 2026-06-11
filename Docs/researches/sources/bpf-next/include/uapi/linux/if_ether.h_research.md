# Research: sources/bpf-next/include/uapi/linux/if_ether.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_ether.h`
Purpose: Ethernet constants, EtherType assignments, frame sizes, and `struct ethhdr`.
Important symbols: length/MTU constants (`ETH_ALEN`, `ETH_HLEN`, `ETH_DATA_LEN`, etc.), extensive EtherType namespace `ETH_P_*`, and packed `struct ethhdr`.
Dependencies/integration: Foundational networking header reused by many other headers in this manifest and across packet/socket tooling.
Risks/study notes: `ETH_P_802_3_MIN` is the key DIX-vs-802.3 discriminator. Numerous unofficial/internal protocol IDs are documented, so tools should not assume all values are IANA-standard.
