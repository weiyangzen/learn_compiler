# Research: sources/bpf-next/drivers/net/xen-netback/xenbus.c

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/net/xen-netback/xenbus.c`
- Purpose: XenStore/Xenbus control plane for netback. It implements backend probe/remove, frontend state transitions, queue/ring discovery, feature negotiation, rate/multicast watches, hotplug coordination, and debugfs inspection hooks.
- Important symbols/config: `netback_probe()`, `frontend_changed()`, `set_backend_state()`, `connect()`, `connect_data_rings()`, `read_xenbus_vif_flags()`, `connect_ctrl_ring()`, watcher registration for `rate` and `request-multicast-control`, plus `CONFIG_DEBUG_FS` helpers exposing ring/NAPI state.
- Integration/risk/study notes: this file is the bridge between XenStore protocol and the runtime objects created in `interface.c`. Failure handling is complex: partially initialized queues are unwound by mixing `xenvif_disconnect_data()`, `xenvif_deinit_queue()`, and `xenvif_disconnect_ctrl()`. The backend assumes XenStore keys such as `request-rx-copy`, queue ring refs, split event channels, and optional control ring are coherent; malformed frontend config is treated as fatal.
