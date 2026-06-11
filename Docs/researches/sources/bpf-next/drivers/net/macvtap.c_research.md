# Research: sources/bpf-next/drivers/net/macvtap.c

Source group: `group-002687-f51940124016`
Grouped report: `Docs/researches/groups/group-002687-f51940124016_research.md`

## `sources/bpf-next/drivers/net/macvtap.c`
- Purpose: macvtap adds TAP userspace access on top of the macvlan core, analogous to how ipvtap layers TAP over ipvlan.
- Important symbols: `struct macvtap_dev` embeds `macvlan_dev` plus `tap_dev`; `macvtap_newlink()` registers TAP rx handling then calls `macvlan_common_newlink()`; `macvtap_dellink()` tears down TAP queues before `macvlan_dellink()`; notifier `macvtap_device_event()` manages tap device nodes and queue resizing.
- Dependencies/config: depends on macvlan exported helpers (`macvlan_common_setup`, `macvlan_common_newlink`, `macvlan_dellink`, `macvlan_link_register`) plus TAP/cdev/class helpers and `TUN_OFFLOADS`.
- Integration role: control-plane shim that reuses macvlan’s forwarding logic while exposing a TAP character device for guest/userspace packet I/O.
- Risks: notifier and newlink error unwinding must keep TAP minor allocation, sysfs links, and rx handler registration consistent; behavior inherits all macvlan mode semantics, so userspace-visible behavior depends on lower-layer configuration.
- Study notes: the file is intentionally small because almost all real networking behavior lives in `macvlan.c`; treat this as glue between TAP infrastructure and macvlan lifecycle.
