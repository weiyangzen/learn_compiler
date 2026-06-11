# Research: sources/bpf-next/net/802/mrp.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/802/mrp.c`
- Purpose: IEEE 802.1Q Multiple Registration Protocol implementation, modeled after GARP but with vector-attribute encoding and an extra periodic state machine input.
- Important symbols: `mrp_applicant_state_table`, `mrp_tx_action_table`, attribute RB-tree helpers, vector-attribute builders/parsers, exported `mrp_request_join/leave()`, applicant/app registration APIs.
- Dependencies: raw packet delivery via `packet_type`, timers, RCU, `<net/mrp.h>`.
- Integration role: backs MVRP and any other MRP application by maintaining applicant state, packing consecutive attribute events into compact vectors, transmitting to multicast MAC, and parsing incoming PDUs.
- Risks: parser/encoder complexity is high; correctness depends on strict offset arithmetic and base-3 event packing. Like GARP, many call sites assume valid applicant pointers. `sizeof(struct mrp_skb_cb) + len <= skb->cb` is guarded, but overlarge attributes are rejected only at request time.
- Study notes: unlike GARP, MRP receive path hooks through `dev_add_pack()` on a dedicated EtherType, not via LLC/STP.
