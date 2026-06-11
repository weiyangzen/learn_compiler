# Research: sources/bpf-next/net/tipc/msg.c

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/msg.c`
- Purpose: core `sk_buff` and TIPC header lifecycle code for allocation, initialization, validation, fragmentation/reassembly, bundling, reversal, and destination reroute.
- Important symbols/config: `BUF_HEADROOM`/`BUF_OVERHEAD` vary with `CONFIG_TIPC_CRYPTO`; `one_page_mtu` caps fallback local builds; `MAX_FORWARD_SIZE` limits payload echoed by `tipc_msg_reverse()`.
- Key routines: `tipc_buf_acquire()`, `tipc_msg_init()/create()`, `tipc_msg_validate()`, `tipc_msg_build()/append()/fragment()/assemble()/reassemble()`, `tipc_msg_try_bundle()/extract()`, `tipc_msg_lookup_dest()`, `__tipc_skb_queue_sorted()`.
- Dependencies/integration: built on `msg.h` field accessors plus kernel skb APIs; calls name lookup via `tipc_nametbl_lookup_anycast()`, MTU logic via `one_page_mtu`, and crypto-sensitive sizing from `crypto.h`. This is the packet-format glue used by links, sockets, and node routing.
- Risks/study notes: ownership is subtle in `tipc_buf_append()` and bundling paths (`*buf` may be consumed/freed); many paths require linear data (`skb_linearize`, `pskb_may_pull`); reassembly correctness depends on fragment type ordering; `tipc_msg_validate()` may replace the skb to fix `truesize`, so callers must honor the double-pointer API.
