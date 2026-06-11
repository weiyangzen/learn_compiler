# Research: sources/bpf-next/net/tipc/addr.c

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/tipc/addr.c`
- Purpose: implements TIPC node identity/address utility routines.
- Important symbols: `tipc_in_scope` (legacy scope/domain matching), `tipc_set_node_id`, `tipc_set_node_addr`, and `tipc_nodeid2string`.
- Dependencies: `tipc_net(net)` state from `core.h`, address mask helpers from `addr.h`, and jiffies/hash helpers.
- Integration role: updates per-net namespace identity fields, derives a trial address, and formats node IDs for logs and management-facing strings.
- Risks: `tipc_set_node_addr` auto-derives a string node ID from numeric address only if no node ID exists; `tipc_nodeid2string` treats many printable characters as already-string input, otherwise hex-encodes raw bytes and trims trailing zeroes, so representation is intentionally lossy/normalized.
