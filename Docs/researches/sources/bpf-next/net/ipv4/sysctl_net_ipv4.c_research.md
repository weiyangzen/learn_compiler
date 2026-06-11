# Research: sources/bpf-next/net/ipv4/sysctl_net_ipv4.c

Source group: `group-004069-3b67584f6a81`
Grouped report: `Docs/researches/groups/group-004069-3b67584f6a81_research.md`

## `sources/bpf-next/net/ipv4/sysctl_net_ipv4.c`

Purpose: registers and validates the `/proc/sys/net/ipv4` sysctl surface for IPv4/TCP/UDP/FIB behavior, including per-netns cloning, bounds checking, side-effect hooks, and a small set of global-only controls.

Important symbols/configuration: helper validators include `ipv4_local_port_range()`, `ipv4_privileged_ports()`, `ipv4_ping_group_range()`, `ipv4_fwd_update_priority()`, congestion-control handlers, fast-open key parsing/reset, ehash/UDP hash readers, and multipath hash policy/seed handlers. The sysctl tables are split between global `ipv4_table[]` and per-netns `ipv4_net_table[]`; per-netns registration is done by `ipv4_sysctl_init_net()` and boot-time global registration by `sysctl_ipv4_init()`. Notable knobs visible here include `tcp_syncookies`, `tcp_fastopen(_key)`, `fib_multipath_hash_*`, `ip_local_port_range`, `ip_unprivileged_port_start`, ICMP rate/behavior, many TCP loss/ECN/buffering/reuse parameters, and UDP/TCP child hash sizing.

Dependencies/integration: relies on generic sysctl handlers (`proc_dointvec*`, `proc_dou8vec_minmax`, `proc_do_large_bitmap`, `proc_dostring`), TCP/UDP/FIB helper APIs for applying changes, netevent notifiers for policy updates, and per-netns `struct net` field layout. It is the control plane counterpart to runtime code in routing, TCP, ICMP, UDP, and inetpeer subsystems.

Risks: many entries are per-netns clones created by pointer offsetting from `init_net`; correctness depends on matching `struct net` layout assumptions. Some writes trigger immediate behavioral changes or notifier broadcasts, so bad validation would have broad impact. Fast Open key parsing is string-based and supports one or two comma-separated keys; malformed input hard-fails. Non-init namespaces get restricted write access for some global entries, and some readbacks intentionally return negative values to signal shared global tables.

Study notes: start with the helper functions, then scan `ipv4_net_table[]` to see exposed knobs and their validators. For route-related research, connect `fib_multipath_hash_*`, `ip_forward_use_pmtu`, and port-range sysctls here back to consumers in `route.c` and TCP code.
