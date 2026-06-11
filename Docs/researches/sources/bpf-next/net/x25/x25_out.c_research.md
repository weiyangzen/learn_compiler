# Research: sources/bpf-next/net/x25/x25_out.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/x25_out.c`
- Purpose: outbound data segmentation, transmit-window handling, and RR/RNR response generation.
- Important symbols/config: `x25_output()` fragments oversized payloads to negotiated packet size and queues skbs; `x25_kick()` enforces send window and clones queued frames into the wire path; `x25_send_iframe()` patches sequence numbers; `x25_enquiry_response()` sends RR/RNR based on receive-busy state.
- Dependencies/integration: works with `sk_write_queue`, `ack_queue`, link transmit, and sequence variables maintained by inbound/state-machine code.
- Risks/study notes: fragmentation depends on prebuilt headers already in skb; partial progress with `MSG_DONTWAIT` can return bytes sent and free the original skb, so caller-side expectations must match.
