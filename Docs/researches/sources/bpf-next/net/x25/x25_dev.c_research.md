# Research: sources/bpf-next/net/x25/x25_dev.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/x25_dev.c`
- Purpose: adapts between network-device frames and X.25 socket/link processing.
- Important symbols/config: `x25_lapb_receive_frame()` copies inbound skb, resolves neighbor, interprets pseudo-interface byte (`X25_IFACE_*`), and dispatches to `x25_receive_data()`/link state transitions; `x25_send_frame()` and `x25_establish_link()` emit device-facing frames.
- Dependencies/integration: sits between `packet_type` registration in `af_x25.c` and socket/link code in `x25_in.c`, `x25_link.c`, `x25_forward.c`.
- Risks/study notes: frame ownership is subtle; receive path clones/copies skb before processing, and forwarding/unknown-frame cases decide whether the caller or callee frees it.
