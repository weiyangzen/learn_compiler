# Research: sources/bpf-next/include/net/sctp/ulpevent.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/ulpevent.h`
- Purpose: compact event payload format used to hand SCTP data/notifications upward to sockets/ULP.
- Important symbols: packed `struct sctp_ulpevent`, `sctp_event2skb()`, `sctp_skb2event()`, constructors like `sctp_ulpevent_make_assoc_change()`, `*_make_rcvmsg()`, `*_make_send_failed_event()`, metadata readers, and notification subscription helpers.
- Dependencies/integration: stored in `skb->cb`, so tightly coupled to skb memory layout and socket receive paths; works with association/chunk objects and notification subscription bits.
- Risks: structure-size pressure is explicit in comments; adding fields can break the skb control-buffer contract. Notification enable/disable logic depends on UAPI type ranges.
- Study notes: this is a transport-specific overlay on generic skb delivery. The packed layout and helper conversions are the important constraints.
