# Research: sources/bpf-next/include/rdma/ib_sysfs.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_sysfs.h`
Purpose: RDMA port sysfs attribute helper layer. Important symbols: `struct ib_port_attribute` with per-port `show`/`store` callbacks, declaration macros `IB_PORT_ATTR_{RW,ADMIN_RW,RO,WO}`, and `ib_port_sysfs_get_ibdev_kobj()` for reverse lookup from `kobject` to `ib_device` + port. Dependencies/integration: thin wrapper on Linux sysfs, providing a standardized attribute type for per-port RDMA exposure. Risks are mostly permission/ownership mistakes in attribute definitions, especially around `0600` admin-only entries; study note: minimal header, but it defines the pattern all port sysfs files follow.
