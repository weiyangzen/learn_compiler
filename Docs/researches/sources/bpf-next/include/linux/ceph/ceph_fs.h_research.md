# Research: sources/bpf-next/include/linux/ceph/ceph_fs.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/ceph/ceph_fs.h`
Purpose: the main CephFS protocol ABI header shared across kernel and userspace, defining message types, protocol versions, mount/session/request/reply structs, inode/layout records, caps, snaps, leases, quotas, and op constants. It depends on `msgr.h` and `rados.h`, integrates all higher-level CephFS message encoding/decoding and capability state machines, and carries high ABI risk because many structs are `packed`, little-endian, versioned (`ceph_mds_request_head`), and partially backward-compatible via legacy/ext unions.
