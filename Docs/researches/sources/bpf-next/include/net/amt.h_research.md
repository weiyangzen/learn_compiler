# Research: sources/bpf-next/include/net/amt.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/amt.h`
- Purpose: internal definitions for AMT (Automatic Multicast Tunneling) devices, message formats, tunnel/group/source state, and relay/gateway bookkeeping.
- Important symbols: protocol enums (`amt_msg_type`, `amt_status`, `amt_event`, filter/action enums); packed wire headers for discovery/advertisement/request/query/update/data; core runtime structs `amt_dev`, `amt_tunnel_list`, `amt_group_node`, `amt_source_node`; sizing/time constants like `AMT_GC_INTERVAL`, `IANA_AMT_UDP_PORT`, `AMT_MAX_TUNNELS`.
- Dependencies/integration: uses siphash/jhash, `net_device`, `gro_cells`, RTNL, delayed work, sk_buff, RCU, and IPv4/optional IPv6 addressing. `netif_is_amt()` identifies devices by rtnl link kind `"amt"`.
- Integration role: this header is both wire-format ABI and in-kernel state contract for AMT tunnel management, group/source filtering, and event/workqueue-driven control flow.
- Risks/study notes: many structs mix locks, delayed work, RCU, flexible arrays, and bitfields. Endianness-sensitive packed headers and 48-bit MAC bitfields are easy breakpoints. Gateway vs relay mode behavior is encoded structurally in different header unions and `amt_dev.mode`.
