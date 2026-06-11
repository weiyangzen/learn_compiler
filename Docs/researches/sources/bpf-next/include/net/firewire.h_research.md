# Research: sources/bpf-next/include/net/firewire.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/firewire.h`
Purpose: pseudo-L2 address and header definitions for FireWire networking. Important symbols: `FWNET_ALEN`, `union fwnet_hwaddr`, `FWNET_HLEN`, and `struct fwnet_header`. Dependencies/integration: supports RFC2734/RFC3146 style IP-over-IEEE1394 framing. Risks/study notes: these are packed wire-layout structs and not Ethernet-compatible despite superficially similar naming.
