# Research: sources/bpf-next/net/openvswitch/vport-internal_dev.h

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/vport-internal_dev.h`
- Purpose: exposes internal-port helpers.
- Important symbols: `ovs_is_internal_dev()`, `ovs_internal_dev_get_vport()`, register/unregister functions.
- Dependencies: includes `datapath.h` and `vport.h`.
- Integration role: lets other OVS code identify internal devices and hook their lifecycle into global vport registration.
- Risks: minimal; correctness depends on `netdev_ops` identity check used by `ovs_is_internal_dev()`.
- Study notes: API is intentionally narrow.
