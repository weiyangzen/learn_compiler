# Research: sources/bpf-next/drivers/net/wireguard/send.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/send.c`
Purpose: outbound packet pipeline from staged inner skbs to handshake packets or encrypted UDP payloads. Important symbols: handshake send helpers, `encrypt_packet`, `wg_packet_send_keepalive`, tx/encrypt workers, `wg_packet_send_staged_packets`.
Dependencies/integration: uses Noise session keys, timers, socket send helpers, queueing pipeline, and per-peer staged packet queue fed by `device.c` xmit and keepalive logic. Risks/study notes: nonce allocation and `sending.is_valid` gating are central correctness points; if keys are absent/expired packets are requeued and a handshake is triggered rather than silently dropped.
