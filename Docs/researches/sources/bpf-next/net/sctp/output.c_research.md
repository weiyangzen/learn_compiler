# Research: sources/bpf-next/net/sctp/output.c

Source group: `group-004136-196c6ad5688f`
Grouped report: `Docs/researches/groups/group-004136-196c6ad5688f_research.md`

## `sources/bpf-next/net/sctp/output.c`
Purpose: packet-level outbound assembly and transmission, including chunk bundling, PMTU/GSO decisions, AUTH/SACK/PAD auto-bundling, checksum setup, and transport handoff.

- `sctp_packet_init()`, `sctp_packet_config()`, and `sctp_packet_reset()` manage per-transport packet assembly state such as `max_size`, `overhead`, `vtag`, bundle flags, and PMTU/route freshness.
- `sctp_packet_append_chunk()` is the public bundling entrypoint. For DATA it first checks congestion/window/Nagle via `sctp_packet_can_append_data()`, then opportunistically inserts AUTH (`sctp_packet_bundle_auth()`), SACK (`sctp_packet_bundle_sack()`), and PAD for PLPMTUD probes (`sctp_packet_bundle_pad()`).
- `__sctp_packet_append_chunk()` enforces size/auth-key compatibility (`sctp_packet_will_fit()`), updates packet flags (`has_data`, `has_sack`, `has_auth`, `has_cookie_echo`), timestamps DATA for RTT/retransmission, and links chunks into `packet->chunk_list`.
- `sctp_packet_pack()` serializes queued chunks into one skb or a frag-list GSO skb, computes HMAC for AUTH chunks, and sets either software CRC or checksum-offload metadata.
- `sctp_packet_transmit()` allocates the skb, writes the SCTP common header, chooses IP fragmentation vs SCTP GSO based on `pathmtu`, `ipfragok`, PLPMTUD state, and device support, starts autoclose timers, and calls the AF-specific transmit function.
- Dependencies: transport PMTU/path cache, AUTH/HMAC helpers, ECN, GSO/frags, socket memory accounting, and SCTP chunk metadata such as TSN/stream assignment.
- Integration role: this is the last SCTP-specific stage before IPv4/IPv6 transmission.
- Risks: packet sizing has several ceilings (`pathmtu`, `packet->max_size`, cwnd-based burst limits); AUTH-key mismatch forces packet flush; non-data/control chunk lifetime differs after packing, so ownership bugs here are costly.
- Study notes: read together with `outqueue.c`; `outqueue` decides what to send and when, `output` decides how it fits into packets.
