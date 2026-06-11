# Research: sources/bpf-next/net/rxrpc/misc.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/misc.c`
- Purpose: exports module-global RxRPC tuning knobs: `rxrpc_max_backlog`, `rxrpc_soft_ack_delay`, `rxrpc_idle_ack_delay`, `rxrpc_rx_window_size`, `rxrpc_rx_mtu`, `rxrpc_rx_jumbo_max`, and optional `rxrpc_inject_rx_delay`.
- Integration/risk/study: these values feed listen backlog, ACK scheduling, receive-window enforcement, and jumbo/PMTU advertisement elsewhere. They are simple globals rather than per-net/per-socket config, so behavior is system-wide for this code path.
