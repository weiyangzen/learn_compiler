# Research: sources/bpf-next/include/trace/events/firewire.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/firewire.h`
- Purpose: modern FireWire core trace surface for async request/response traffic, PHY packets, bus reset handling, self-ID parsing, and isochronous context lifecycle/queue/completion events.
- Important symbols/config: `TRACE_SYSTEM firewire`; many local header-decoding macros for async and self-ID packets; reusable event classes for outbound/inbound async and isoc operations; custom `DEFINE_EVENT_PRINT` variants to change request/response formatting.
- Dependencies/integration: depends on FireWire core types (`fw_iso_context`, `fw_iso_packet`) and constants/macros from `linux/firewire*.h` plus comments pointing to driver-local packet-definition headers. This file is tightly coupled to packet layout and bus protocol encoding.
- Risks/study notes: trace formatting embeds decoded wire protocol fields, so bitfield macros must stay exact; dynamic arrays copy packet headers/data/self-ID streams and thus reflect protocol byte layout directly; several events are conditioned on `ctx->type`. Study by protocol family: async transactions, PHY/bus reset, self-ID topology, then isochronous DMA contexts.
