# Research: sources/bpf-next/drivers/net/wireguard/socket.h

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/socket.h`
Purpose: socket API declarations plus debug logging macro that formats skb endpoints. Dependencies/integration: imported widely by send/receive/device/netlink.
Study notes: `net_dbg_skb_ratelimited` is conditionally compiled, so diagnostics differ materially between debug and non-debug builds.
