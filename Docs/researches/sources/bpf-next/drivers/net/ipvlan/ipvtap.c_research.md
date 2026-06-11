# Research: sources/bpf-next/drivers/net/ipvlan/ipvtap.c

Source group: `group-002687-f51940124016`
Grouped report: `Docs/researches/groups/group-002687-f51940124016_research.md`

## `sources/bpf-next/drivers/net/ipvlan/ipvtap.c`
- Purpose: ipvtap wraps ipvlan with TAP character-device plumbing so an ipvlan-backed netdevice can be accessed through `/dev/tapX` style userspace queues.
- Important symbols: `struct ipvtap_dev` embeds `ipvl_dev` plus `tap_dev`; `ipvtap_newlink()` registers a TAP rx handler before delegating to `ipvlan_link_new()`; `ipvtap_dellink()` removes queues then calls `ipvlan_link_delete()`; notifier `ipvtap_device_event()` creates/destroys device nodes and resizes TAP queues.
- Dependencies/config: depends on `tap_*` helpers, cdev/class infrastructure, `tap_handle_frame`, and ipvlan exported setup/link functions; `TUN_OFFLOADS` defines supported TAP offloads.
- Integration role: thin adapter layer reusing ipvlan’s control/data path while exposing a TAP userspace endpoint and device node lifecycle.
- Risks: order matters because TAP registration happens before ipvlan newlink and must be unwound on failure; notifier-driven sysfs/device-node setup must track `tap.minor` carefully to avoid leaks or double frees.
- Study notes: compare directly with `macvtap.c`; both follow the same pattern, differing mainly in whether the underlying virtual NIC core is ipvlan or macvlan.
