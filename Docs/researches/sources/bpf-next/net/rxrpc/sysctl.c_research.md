# Research: sources/bpf-next/net/rxrpc/sysctl.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/rxrpc/sysctl.c`
- Purpose: registers RxRPC runtime tunables under `net/rxrpc`.
- Important symbols/configuration: `rxrpc_sysctl_table[]` exposes timing knobs (`soft_ack_delay`, `idle_ack_delay`, idle connection expiry), optional injected receive delay under `CONFIG_AF_RXRPC_INJECT_RX_DELAY`, and non-time limits like `reap_client_conns`, `max_backlog`, `rx_window_size`, `rx_mtu`, and `rx_jumbo_max`.
- Dependencies: kernel sysctl handlers such as `proc_doulongvec_minmax`, `proc_doulongvec_ms_jiffies_minmax`, and `proc_dointvec_minmax`; RxRPC globals declared elsewhere.
- Integration role: provides operator-facing control of protocol timing and queue/window sizing without rebuilding the kernel.
- Risks: handlers mix raw millisecond values and ms-to-jiffies conversions, so the comments matter; registration is against `init_net`, so this is not defining per-netns tables here.
- Study notes: read the chosen proc handler before assuming units or storage format for any given variable.
