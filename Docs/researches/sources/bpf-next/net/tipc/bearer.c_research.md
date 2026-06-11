# Research: sources/bpf-next/net/tipc/bearer.c

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/tipc/bearer.c`
- Purpose: manages TIPC bearers and media backends: media lookup, bearer enable/disable/reset, L2 attach/detach, packet TX/RX dispatch, device event handling, loopback tracing, and generic-netlink bearer/media management commands.
- Important symbols: `media_info_array`, `tipc_media_find`, `tipc_bearer_find`, `tipc_enable_bearer`, `bearer_disable`, `tipc_enable_l2_media`, `tipc_bearer_xmit*`, `tipc_l2_rcv_msg`, `tipc_l2_device_event`, and numerous `tipc_nl_*` handlers.
- Configuration/dependencies: conditional media backends (`udp_media_info`, `ib_media_info`) and crypto wrapping (`CONFIG_TIPC_CRYPTO`). Depends on netdevice notifiers, packet taps, discovery/monitor/node/netlink subsystems, and media-specific callbacks.
- Integration role: this is the abstraction layer between TIPC core/link logic and concrete media implementations. It owns bearer identity/priority/domain state, device binding, RX packet type registration, and userspace configuration via genetlink.
- Risks: enabling logic enforces at most three bearers and at most two at the same priority, with priority auto-adjustment; lifetime is mixed RTNL + RCU + refcount based; receive path trusts `dev->tipc_ptr` / `orig_dev->tipc_ptr`; many netlink setters mutate live bearer/media properties directly. Good study targets are `tipc_enable_bearer`, `tipc_disable_l2_media`, and notifier-driven reset/disable behavior.
