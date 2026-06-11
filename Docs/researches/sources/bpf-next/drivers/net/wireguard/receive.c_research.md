# Research: sources/bpf-next/drivers/net/wireguard/receive.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/receive.c`
Purpose: inbound packet pipeline from UDP skb to handshake handling or decrypted inner packet delivery. Important symbols: `prepare_skb_header`, `wg_receive_handshake_packet`, `decrypt_packet`, `counter_validate`, `wg_packet_rx_poll`, `wg_packet_decrypt_worker`, `wg_packet_receive`.
Dependencies/integration: consumes socket-delivered packets, ratelimiter/cookie validation, Noise handshake/session state, per-device decrypt queue, per-peer NAPI receive ordering, allowed IP source validation, and timers. Risks/study notes: header trimming/pulling is careful to preserve endpoint info; replay protection and staged key promotion happen on receive; bad packets increment specific netdevice stats and are dropped after validation stages.
