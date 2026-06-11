# Research: sources/bpf-next/kernel/taskstats.c

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/taskstats.c`
- Purpose: generic-netlink export of per-task/per-thread-group accounting data and per-CPU exit notifications to registered listeners.
- Important symbols: `family`, `taskstats_ops`, `prepare_reply()`, `send_cpu_listeners()`, `fill_stats*()`, `taskstats_exit()`, per-CPU `listener_array`, `taskstats_tgid_alloc()`.
- Dependencies/config: depends on generic netlink, task accounting helpers (`delayacct`, `bacct`, `xacct`), pid/user namespaces, cgroupstats, per-CPU state, and a `KMEM_CACHE(taskstats, ...)`.
- Integration role: userland ABI for task accounting queries by PID/TGID, cgroup stats retrieval, and CPU-mask-based exit event subscriptions.
- Risks: only init user/pid namespaces may register listeners; listener delivery clones skb per recipient and lazily removes dead listeners; thread-group stats aggregation mixes cached exit stats with live-thread sampling and needs signal locking/RCU correctness.
- Study notes: `taskstats_exit()` builds PID data always and TGID data only when group stats storage exists and the group is dead; netlink payload layout is nested via `mk_reply()`.
