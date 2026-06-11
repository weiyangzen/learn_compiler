# Research: sources/bpf-next/net/core/lock_debug.c

Source group: `group-004048-0d449f8275ac`
Grouped report: `Docs/researches/groups/group-004048-0d449f8275ac_research.md`

## `sources/bpf-next/net/core/lock_debug.c`
Purpose: runtime lock-order/assertion checker for netdevice notifier events. Important symbols: `netdev_debug_event()` switches on `enum netdev_cmd` and asserts the expected locking context (`netdev_assert_locked`, `netdev_ops_assert_locked`, `ASSERT_RTNL`, or `ASSERT_RTNL_NET`) for each event; per-net and global notifier registration is wired through `rtnl_net_debug_net_ops`, `rtnl_net_debug_block`, and `rtnl_net_debug_init()`. Dependencies/config: depends on notifier infrastructure, net namespaces, generic per-net storage, and lock assertion helpers from `netdev_lock.h`; installed via `subsys_initcall`. Integration role: diagnostic infrastructure to catch incorrect notifier-call locking during development/debug builds. Risks/study notes: the exhaustive switch is intentionally kept without a `default` so new enum values trigger compiler warnings; it is validation code, not datapath logic.
