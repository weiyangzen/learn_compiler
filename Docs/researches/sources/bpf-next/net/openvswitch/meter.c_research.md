# Research: sources/bpf-next/net/openvswitch/meter.c

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/meter.c`
- Purpose: implements OVS datapath meters, generic-netlink control plane, dynamic meter table sizing, and runtime token-bucket enforcement.
- Important symbols: `ovs_meter_cmd_set/get/del/features()`, `ovs_meter_execute()`, `dp_meter_create()`, `attach_meter()/detach_meter()`, `lookup_meter()`, `dp_meter_genl_family`.
- Dependencies: uses `meter.h`, `datapath.h`, generic netlink, RCU, and `struct ovs_flow_stats` for meter/band accounting.
- Integration role: backs `OVS_ACTION_ATTR_METER` semantics and exposes meter CRUD to userspace through the `OVS_METER_FAMILY` genl family.
- Risks: meter table is a direct hash slot array with `id % n_meters`; the code assumes sparse collisions are avoided by ID allocation policy, not chaining. Realloc/shrink logic avoids moving occupied high-half entries to preserve hash positions.
- Risks: runtime accounting uses millisecond deltas and per-band buckets in either bits or 1/1000 packets. Extremely delayed updates are clamped by `max_delta_t` to avoid overflow.
- Study notes: only drop bands are supported (`DP_MAX_BANDS` is 1 in the header). `OVS_METER_ATTR_CLEAR` actually controls whether stats are preserved on replace via `keep_stats`.
