# Research: sources/bpf-next/drivers/net/arcnet/capmode.c

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/arcnet/capmode.c`
- **Purpose:** ARCNET CAP mode encapsulation that carries a userspace-visible cookie and generates ACK/status packets back up the stack after transmit.
- **Important symbols:** `rx()`, `build_header()`, `prepare_tx()`, `ack_tx()`, and `capmode_proto`; received ACKs use protocol byte `0`.
- **Dependencies:** ARCNET core protocol API and SKB handling; relies on `lp->outgoing.skb` from the core TX path for ACK generation.
- **Integration role:** Another `ArcProto` implementation, intended for applications that need transmit-status feedback and a 4-byte cookie.
- **Risks:** The RX/TX logic manually shuffles bytes around the extra cookie field, so layout assumptions are fragile. `capmode_proto.suffix` is `'r'`, the same as raw mode in visible code, which may be intentional or may complicate debugging/identification.
- **Study notes:** Unlike raw mode, this protocol meaningfully uses `ack_tx()` and keeps `lp->outgoing.proto` active until the acknowledgment packet is synthesized.
