# Research: sources/bpf-next/net/l2tp/l2tp_core.h

Source group: `group-004085-cf650e8e476a`
Grouped report: `Docs/researches/groups/group-004085-cf650e8e476a_research.md`

## `sources/bpf-next/net/l2tp/l2tp_core.h`
- Purpose: shared internal ABI for L2TP core and companion modules.
- Important symbols: `struct l2tp_session` and `struct l2tp_tunnel` define runtime state, refs, stats, callbacks, reorder queues, cookies, and socket association; `struct l2tp_session_cfg` and `struct l2tp_tunnel_cfg` are creation-time config carriers; `struct l2tp_nl_cmd_ops` is the pseudowire plug-in interface used by netlink management.
- Dependencies: includes socket/dst headers and optionally XFRM; exposes helpers used across `l2tp_core.c`, `l2tp_eth.c`, `l2tp_ip.c`, `l2tp_ip6.c`, and `l2tp_netlink.c`.
- Integration role: this header is the contract for pseudowire modules and transport modules, including exported create/register/delete/lookups and small inline helpers like `l2tp_get_l2specific_len()` and `l2tp_v3_ensure_opt_in_linear()`.
- Risks: object lifetimes depend on callers respecting refcount semantics documented here; many fields are callback-driven and not internally guarded beyond the stated locking/RCU conventions.
- Study notes: read the comments on `recv_skb`, `session_close`, and the two-step create/register model; they explain most cross-file interactions.
