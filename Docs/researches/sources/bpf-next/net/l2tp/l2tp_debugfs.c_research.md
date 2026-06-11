# Research: sources/bpf-next/net/l2tp/l2tp_debugfs.c

Source group: `group-004085-cf650e8e476a`
Grouped report: `Docs/researches/groups/group-004085-cf650e8e476a_research.md`

## `sources/bpf-next/net/l2tp/l2tp_debugfs.c`
- Purpose: debugfs renderer for inspecting L2TP tunnels and sessions.
- Important symbols: `rootdir`, `struct l2tp_dfs_seq_data`, and the `seq_operations` implement `/sys/kernel/debug/l2tp/tunnels`; `l2tp_dfs_next_tunnel()` and `l2tp_dfs_next_session()` advance with held refs; `l2tp_dfs_seq_tunnel_show()` and `l2tp_dfs_seq_session_show()` print core state and delegate to per-session `show()`.
- Dependencies: gated by `CONFIG_L2TP_DEBUGFS`; depends on `l2tp_core.h`, seq_file, debugfs, net namespaces, and socket/address helpers.
- Integration role: operational observability layer for the L2TP subsystem. It traverses exported core lookup APIs rather than touching private IDRs directly.
- Risks: namespace selection is based on the opener PID via `get_net_ns_by_pid(current->pid)`, so visibility is namespace-relative; ref handling across seq iteration is careful and easy to break if extended.
- Study notes: output format mirrors core/session stats and optional pseudowire-specific details. Session `show()` hooks are the extension point.
