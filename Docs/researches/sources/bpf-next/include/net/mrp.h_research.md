# Research: sources/bpf-next/include/net/mrp.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mrp.h`
Purpose: protocol and state-machine definitions for Multiple Registration Protocol. Important symbols are PDU/message/vector-attribute headers, applicant/event/action enums, `mrp_attr`, application/applicant/port structs, skb CB accessor, and join/leave/init APIs. Dependencies are netdevice, skb, RB trees, timers, and packet_type; integration role is generic MRP framework used by specific applications such as MVRP. Risks/study notes: applicant state is timer- and queue-driven with explicit locking; `mrp_cb()` overlays `skb->cb`, so coexistence with other users depends on protocol ownership of the skb.
