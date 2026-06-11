# Research: sources/bpf-next/drivers/infiniband/core/sysfs.c

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/sysfs.c`
Purpose: builds RDMA core sysfs representation for devices and ports, including static port attributes, GID/PKey tables, PMA counters, and HW statistics.

- Important symbols: device attrs (`node_type`, `node_guid`, `sys_image_guid`, `fw_ver`, `node_desc`), setup/teardown APIs `ib_setup_device_attrs()`, `ib_setup_port_attrs()`, `ib_free_port_attrs()`, client-group helpers `ib_port_register_client_groups()` / `ib_port_unregister_client_groups()`, and lookup helper `ib_port_sysfs_get_ibdev_kobj()`.
- Sysfs structure: creates `ports/<port>/gids`, `pkeys`, `counters`, `gid_attrs/{ndevs,types}`, plus optional `hw_counters` groups at device or port scope. Dynamic attribute arrays are built with flexible structs and per-entry show/store callbacks.
- Dependencies: device/port query ops, PMA MAD `process_mad`, GID cache lookup, RDMA HW stats allocation/fetch callbacks, netdevice naming, and sysfs/kobject APIs.
- Integration role: exposes both static capability/state and dynamic counters to userspace tools. PMA fallback/extended/no-IETF counter group selection is driven by `IB_PMA_CLASS_PORT_INFO`.
- Risks: substantial dynamic allocation and multi-stage sysfs creation means cleanup ordering matters; backward-compatibility behavior intentionally returns zero GIDs instead of errors for unreadable entries; stats caching depends on correct driver `get_hw_stats()` semantics.
- Study notes: this file is both ABI surface and compatibility glue. The distinction between core-created groups and driver-supplied `device->ops.port_groups` is important.
