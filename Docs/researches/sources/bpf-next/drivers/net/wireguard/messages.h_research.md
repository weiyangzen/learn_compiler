# Research: sources/bpf-next/drivers/net/wireguard/messages.h

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/messages.h`
Purpose: protocol constants and on-wire message layouts for Noise/WireGuard. Important symbols: key/tag lengths, cookie/counter/rekey limits, `message_*` structs, `message_data_len`, `MESSAGE_PADDING_MULTIPLE`, `DATA_PACKET_HEAD_ROOM`, `HANDSHAKE_DSCP`.
Dependencies/integration: shared by crypto, send/receive, socket, and netlink code; defines binary packet ABI. Risks/study notes: structure layout and computed sizes directly affect interoperability; constants such as `MAX_STAGED_PACKETS`, `REJECT_AFTER_MESSAGES`, and timing limits drive both security and queue behavior.
