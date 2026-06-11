# Research: sources/bpf-next/net/core/dev_ioctl.c

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/dev_ioctl.c`
- Purpose: implements classic network device ioctl handling, including `ifreq`/`ifconf` dispatch, permission checks, compatibility handling, hardware timestamping ioctls, and driver-private ioctl routing.
- Important symbols: `dev_ifconf()` for `SIOCGIFCONF`; `dev_ifsioc_locked()` for read-only fast-path ioctls under RCU; `dev_ifsioc()` for RTNL-serialized mutating ioctls; `dev_ioctl()` as the public dispatcher; `net_hwtstamp_validate()`, `dev_get_hwtstamp_phylib()`, and `dev_set_hwtstamp_phylib()` for timestamp configuration policy.
- Compatibility/configuration: handles `in_compat_syscall()` for `ifconf` and `ifmap` layout differences; pulls in DSA/phylib/PTP/wext support conditionally through included stubs and helper APIs rather than local `#ifdef`s.
- Integration role: this is the bridge from userspace ioctl ABI to netdevice core APIs in `dev_api.c` and driver `netdev_ops`. It also invokes `dev_load()` to autoload `netdev-*` modules when a named interface is absent.
- Locking/ordering: read-only getters use RCU; mutating requests use `rtnl_net_lock(net)` plus internal per-device ops locks; multicast list mutation ioctls call `netif_rx_mode_sync()` after `dev_mc_add_global()` / `dev_mc_del_global()` to preserve visibility.
- Risks/study notes: hwtstamp code is policy-heavy and easy to regress. It prefers phylib timestamping when present, optionally mirrors requests through the netdev when `see_all_hwtstamp_requests` is set, and may roll back netdev-side config if PHY programming fails. Permission checks differ between global `capable()` and namespace-aware `ns_capable()` depending on command.
