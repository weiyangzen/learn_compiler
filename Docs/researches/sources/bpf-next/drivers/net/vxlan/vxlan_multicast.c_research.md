# Research: sources/bpf-next/drivers/net/vxlan/vxlan_multicast.c

Source group: `group-002716-7fd7e82cfeb8`
Grouped report: `Docs/researches/groups/group-002716-7fd7e82cfeb8_research.md`

## `sources/bpf-next/drivers/net/vxlan/vxlan_multicast.c`
- **Purpose:** Handles IGMP/MLD group membership for VXLAN devices, including default remote multicast groups and per-VNI multicast groups when VNIFILTER is enabled.
- **Important symbols/config:** `vxlan_igmp_join()` / `vxlan_igmp_leave()` perform IPv4 or IPv6 socket group operations; `vxlan_group_used()` checks whether a group is still shared by another running VXLAN device on the same socket; `vxlan_multicast_join()` / `vxlan_multicast_leave()` are the open/stop hooks used by core.
- **Dependencies:** Requires live VXLAN sockets from `vxlan_core.c`, per-net VXLAN device tracking from `struct vxlan_net`, and VNIFILTER structures for per-VNI group enumeration.
- **Integration role:** Prevents duplicate or premature multicast membership changes when sockets are shared across devices or VNIs. Core open/close and changelink flows depend on this to keep multicast subscriptions aligned with configuration.
- **Risks:** Correctness depends on socket sharing/refcount assumptions in `vxlan_group_used()`. Per-VNI leave logic uses group-sharing checks across devices, so mismatched interface indices or stale VNIFILTER state could leak or drop subscriptions. IPv4 and IPv6 behavior diverge behind `CONFIG_IPV6`.
- **Study notes:** The key distinction is “group used by socket peers” versus “group used by this device’s VNI list”. The VNIFILTER path adds a second layer of multicast membership management beyond the default destination.
