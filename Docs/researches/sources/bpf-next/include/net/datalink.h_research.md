# Research: sources/bpf-next/include/net/datalink.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/datalink.h`
Purpose: minimal descriptor for datalink/LLC protocol handlers. Important symbols: `struct datalink_proto` with protocol type bytes, associated `llc_sap`, header length, receive callback, request callback, and list node. Dependencies/integration: plugs protocol handlers into lower-layer datalink reception/transmit dispatch. Risks/study notes: this is a small legacy-style interface; ownership/lifetime of registered handlers is external to this header.
