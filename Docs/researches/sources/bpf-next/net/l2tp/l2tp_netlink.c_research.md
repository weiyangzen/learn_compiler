# Research: sources/bpf-next/net/l2tp/l2tp_netlink.c

Source group: `group-004085-cf650e8e476a`
Grouped report: `Docs/researches/groups/group-004085-cf650e8e476a_research.md`

## `sources/bpf-next/net/l2tp/l2tp_netlink.c`
- Purpose: generic-netlink management plane for creating, deleting, modifying, querying, and dumping L2TP tunnels and sessions.
- Important symbols: `l2tp_nl_family`, `l2tp_nl_ops[]`, `l2tp_nl_policy[]`, and `l2tp_nl_cmd_ops[]`; `l2tp_nl_cmd_tunnel_create()` and `l2tp_nl_cmd_session_create()` are the key provisioning entry points; `l2tp_nl_tunnel_send()` and `l2tp_nl_session_send()` encode state/stats to netlink replies and multicast notifications.
- Dependencies: depends on generic netlink, `linux/l2tp.h` attributes/commands, and the core tunnel/session APIs plus pseudowire plug-in ops from `l2tp_core.h`.
- Integration role: central control interface for L2TPv3 management. It provisions core tunnels, dispatches session creation to pseudowire modules such as `l2tp_eth`, and exposes dump/get APIs for operational tooling.
- Risks: most ops use `GENL_DONT_VALIDATE_STRICT`, so semantic validation is largely manual in command handlers; session creation can trigger module autoload based on pseudowire type; stats and address encoding vary by encapsulation and AF, so user/kernel ABI coupling is tight.
- Study notes: read create flows in tandem with core registration functions. The netlink layer does not implement pseudowires itself; it selects a registered `l2tp_nl_cmd_ops[pw_type]` backend.
