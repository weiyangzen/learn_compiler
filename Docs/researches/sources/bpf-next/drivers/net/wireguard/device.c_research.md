# Research: sources/bpf-next/drivers/net/wireguard/device.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/device.c`
Purpose: WireGuard netdevice lifecycle and registration glue: `wg_open`, `wg_stop`, `wg_xmit`, `wg_newlink`, `wg_destruct`, module-global notifier setup, per-netns exit handling. Important symbols: `device_list`, `netdev_ops`, `link_ops`, PM/VM notifiers, `wg_device_init/uninit`.
Dependencies/integration: orchestrates sockets, peer list, queueing, timers, ratelimiter, allowed IP lookup, and rtnetlink/genl registration; `wg_xmit()` is the tunnel ingress path from kernel networking into WireGuard peer selection and staged packet queues. Risks/study notes: heavy lock/RCU interplay (`device_update_lock`, RTNL, `rcu_barrier()`), error-unwind paths in `wg_newlink()`, and `wg_xmit()`’s mixed return/error behavior (`netdev_tx_t` but negative errno-style values on failure paths) are worth tracing.
