# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_hdr.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_hdr.h`
- Purpose: packet metadata carrier plus inline accessors/builders for RoCE transport headers.
- Important symbols: `struct rxe_pkt_info` fits inside `skb->cb`; header structs for BTH, RDETH, DETH, RETH, FETH, ATMETH, AETH, ATMACK, IMMDT, IETH; accessors like `bth_psn()`, `aeth_syn()`, `reth_rkey()`, `payload_addr()`, `payload_size()`.
- Dependencies: relies on `rxe_opcode[]` metadata defined elsewhere for per-opcode header offsets/lengths; assumes `skb->cb` is large enough.
- Integration role: foundational binary/protocol layer for RXE packet encode/decode, used by sender/receiver/completer and ICRC generation.
- Risks: ABI/protocol correctness is concentrated here. Bit masks, endianness, reserved-bit handling, and `BUILD_BUG_ON(sizeof(struct rxe_pkt_info) > sizeof(skb->cb))` are critical.
- Study notes: this is the most important file for on-wire format understanding. Read it before completer/requester logic.
