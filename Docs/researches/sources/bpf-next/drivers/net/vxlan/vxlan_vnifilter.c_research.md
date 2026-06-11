# Research: sources/bpf-next/drivers/net/vxlan/vxlan_vnifilter.c

Source group: `group-002716-7fd7e82cfeb8`
Grouped report: `Docs/researches/groups/group-002716-7fd7e82cfeb8_research.md`

## `sources/bpf-next/drivers/net/vxlan/vxlan_vnifilter.c`
- **Purpose:** Implements VNI filtering for collect-metadata VXLAN devices: per-VNI admission, per-VNI multicast group overrides, stats, rtnetlink tunnel messages, and socket/VNI index maintenance.
- **Important symbols/config:** `vxlan_vni_rht_params` defines the VNI hash; `vxlan_vs_add_vnigrp()` / `vxlan_vs_del_vnigrp()` attach VNI nodes to socket hash buckets; `vxlan_vnifilter_count()` updates per-VNI stats; `vxlan_vni_add()` / `vxlan_vni_del()` change membership; `vxlan_vnifilter_process()` handles `RTM_NEWTUNNEL`/`RTM_DELTUNNEL`.
- **Dependencies:** Depends on core VXLAN socket and FDB helpers, multicast join/leave helpers, per-VNI types from `net/vxlan.h`, rtnetlink tunnel message formats, and per-cpu stats primitives.
- **Integration role:** This is the metadata-mode scaling layer: instead of a single device VNI, one collect-metadata socket can admit many VNIs, each optionally with its own multicast group and its own default all-zero-MAC FDB entry.
- **Risks:** Range operations (`start_vni`..`end_vni`) apply incrementally and stop on first error, so callers need to assume partial success is possible. Updating per-VNI groups touches FDB state and multicast membership together, making rollback and ordering sensitive. Feature validity is enforced elsewhere too, so behavior depends on `VXLAN_F_VNIFILTER` and `VXLAN_F_COLLECT_METADATA` remaining consistent.
- **Study notes:** The important mental model is that each `vxlan_vni_node` acts like a mini logical VXLAN endpoint hanging off a shared device/socket. Follow add/update/delete paths together with `vxlan_group_used()` and default FDB entry maintenance.
