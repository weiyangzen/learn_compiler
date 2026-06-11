# Research: sources/bpf-next/include/trace/events/bridge.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/trace/events/bridge.h`
- Purpose: bridge-layer tracepoints for FDB and MDB events.
- Important symbols/configuration: events include `br_fdb_add`, `br_fdb_external_learn_add`, `fdb_delete`, `br_fdb_update`, and `br_mdb_full`. They capture bridge device/port names, MAC addresses, VLAN IDs, netlink flags, and multicast group/source addressing.
- Dependencies/integration: depends on `linux/netdevice.h`, `linux/tracepoint.h`, and directly includes bridge-private internals via `../../../net/bridge/br_private.h`, so it is tightly coupled to in-tree bridge implementation structures like `net_bridge`, `net_bridge_port`, `net_bridge_fdb_entry`, and `br_ip`.
- Integration role: FDB traces focus on learn/add/update/delete flows; `br_mdb_full` serializes either MAC, IPv4-mapped, or IPv6 multicast identifiers depending on `group->proto`.
- Risks/study notes: IPv6 handling is inside `#if IS_ENABLED(CONFIG_IPV6)`, so the `else` branch is config-sensitive. `br_mdb_full` overloads output fields by address family, which is compact but requires readers to interpret `af` correctly.
