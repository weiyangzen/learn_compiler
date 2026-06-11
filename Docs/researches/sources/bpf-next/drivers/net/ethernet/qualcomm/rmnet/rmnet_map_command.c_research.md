# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_map_command.c

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_map_command.c`
- Purpose: handles RMNET MAP control frames, currently flow enable/disable.
- Important symbols: `rmnet_map_command()` dispatches on `command_name`; `rmnet_map_do_flow_control()` resolves mux ID to endpoint VND and calls `rmnet_vnd_do_flow_control()`; `rmnet_map_send_ack()` mutates the inbound skb into an ACK and transmits it via the underlying device’s `ndo_start_xmit`.
- Dependencies/integration: depends on MAP header layout, endpoint lookup from `rmnet_config.h`, and queue control in `rmnet_vnd.c`.
- Risks: unsupported/invalid commands free the skb and do not ACK; only `RMNET_MAP_COMMAND_ACK` triggers a reply, despite comments mentioning N/ACK. ACK transmission grabs `netif_tx_lock()` and directly invokes `ndo_start_xmit`, so driver TX path assumptions matter.
- Study notes: the code deliberately ignores per-IP-family flow control and toggles a single VND queue state.
