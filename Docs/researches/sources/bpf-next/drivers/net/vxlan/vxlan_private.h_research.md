# Research: sources/bpf-next/drivers/net/vxlan/vxlan_private.h

Source group: `group-002716-7fd7e82cfeb8`
Grouped report: `Docs/researches/groups/group-002716-7fd7e82cfeb8_research.md`

## `sources/bpf-next/drivers/net/vxlan/vxlan_private.h`
- **Purpose:** Private shared header for the VXLAN driver split, defining internal structs, inline helpers, externs, and cross-file function declarations.
- **Important symbols/config:** `struct vxlan_net` tracks per-net devices/sockets; `struct vxlan_fdb` and `struct vxlan_fdb_key` define forwarding entries; `NTF_VXLAN_ADDED_BY_USER` extends neighbor flags; helpers like `vni_head()`, `vs_head()`, `first_remote_rcu()`, `vxlan_nla_get_addr()`, and `vxlan_vnifilter_lookup()` encapsulate common access patterns.
- **Dependencies:** Builds on types from `net/vxlan.h` and general netlink/rhashtable infrastructure. IPv4/IPv6 helper implementations are compiled conditionally with `CONFIG_IPV6`.
- **Integration role:** This header is the contract between `vxlan_core.c`, `vxlan_mdb.c`, `vxlan_multicast.c`, and `vxlan_vnifilter.c`; it centralizes shared data layout, which is critical because these files manipulate each other’s objects under RCU.
- **Risks:** Inline helpers assume caller-side locking/RCU rules but do not enforce them beyond a few access patterns. Address parsing is length-based, so malformed-but-sized netlink payloads depend on higher-level policy validation to remain safe/meaningful.
- **Study notes:** Use this header to map ownership: FDB logic lives in core, multicast join/leave in `vxlan_multicast.c`, MDB in `vxlan_mdb.c`, and metadata-VNI filtering in `vxlan_vnifilter.c`.
