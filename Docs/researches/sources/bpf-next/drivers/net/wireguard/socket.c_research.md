# Research: sources/bpf-next/drivers/net/wireguard/socket.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/socket.c`
Purpose: UDP socket setup, reinit, send, receive callback, endpoint extraction/update, and route-cache handling for IPv4/IPv6. Important symbols: `send4`, `send6`, `wg_socket_init/reinit`, `wg_socket_send_*`, `wg_socket_endpoint_from_skb`, `wg_receive`.
Dependencies/integration: boundary with kernel UDP tunnel APIs; receive callback hands skbs into `wg_packet_receive`, send helpers are used by handshake/data/control replies. Risks/study notes: endpoint source-address cache invalidation is important when routes/fwmark/listen port change; socket replacement relies on RCU + `synchronize_net()` before freeing old sockets.
