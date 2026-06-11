# Research: sources/bpf-next/net/ipv6/sysctl_net_ipv6.c

Source group: `group-004083-b3e0085522be`
Grouped report: `Docs/researches/groups/group-004083-b3e0085522be_research.md`

## `sources/bpf-next/net/ipv6/sysctl_net_ipv6.c`
- Purpose: registers IPv6 sysctl knobs globally and per-network-namespace, including route and ICMP subtrees.
- Important symbols: `ipv6_table_template[]` is the per-net template; `ipv6_rotable[]` is global-only; `ipv6_sysctl_net_init()` clones the template and retargets `.data` pointers from `init_net` to the current `struct net`.
- Configuration highlights: exposes flowlabel behavior, bind/echo/nonlocal-bind flags, IPv6 option size limits, multipath hash policy/fields, seg6 flowlabel, fib notification mode, and IOAM6 IDs with min/max handlers.
- Dependencies: uses generic sysctl handlers (`proc_dou8vec_minmax`, `proc_dointvec`, `proc_doulongvec_minmax`), IPv6 route/ICMP sysctl helper tables, netevent notifications for multipath hash updates, and optional CALIPSO knobs under `CONFIG_NETLABEL`.
- Integration role: `ipv6_sysctl_register()` installs the root read-only table under `init_net` and a pernet subsystem that creates `net/ipv6`, `net/ipv6/route`, and `net/ipv6/icmp` trees for each namespace.
- Risks: the per-net rebasing uses pointer arithmetic on copied `ctl_table` entries, so template/data layout assumptions matter; init/exit paths assume headers exist and free `ctl_table_arg` allocations in matching order.
- Study notes: the interesting part is not the individual sysctls but the namespace registration pattern and the notifier hooks in the two multipath handlers.
