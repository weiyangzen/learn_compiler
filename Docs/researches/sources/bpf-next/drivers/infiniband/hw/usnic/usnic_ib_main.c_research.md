# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_main.c

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_main.c`
Purpose: module entrypoint and top-level PF/VF discovery, RDMA device registration, notifier wiring, and lifecycle management. Important symbols: netdevice/inet notifier handlers, `usnic_dev_ops`, `usnic_ib_device_add/remove`, `usnic_ib_discover_pf`, PCI probe/remove, and module init/exit. Dependencies/integration: ties PCI VF devices to a shared PF-facing `ib_device`, registers sysfs/debugfs/transport subsystems, mirrors netdev/IP events into IB port/GID/QP events, and requires IOMMU at probe time. Risks/study notes: PF lifetime is refcounted by VF presence via `kref`, notifier-driven state changes can force active QP groups to error, and event ordering/locking around `usdev_lock` is important to avoid stale MAC/IP/MTU/link state.
