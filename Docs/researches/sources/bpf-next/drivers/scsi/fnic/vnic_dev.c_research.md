# Research: sources/bpf-next/drivers/scsi/fnic/vnic_dev.c

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_dev.c`
Purpose: core vNIC device abstraction covering BAR resource discovery, DMA ring allocation, device-command transport (legacy devcmd and devcmd2), cached notify/fw/stats buffers, and register/unregister lifecycle. Important symbols/config: `struct vnic_dev`, resource discovery in `vnic_dev_discover_res()`, ring sizing/alignment in `vnic_dev_desc_ring_size()`, coherent ring alloc/free, command executors `vnic_dev_cmd1()` and `vnic_dev_cmd2()`, devcmd2 setup/teardown, and many thin wrappers around firmware commands (`CMD_*`). Dependencies/integration: depends on resource metadata in `vnic_resource.h`, devcmd ABI in `vnic_devcmd.h`, queue helpers from `vnic_wq.h`, and PCI DMA/MMIO services; this is the central substrate all FNIC queue/control modules use. Risks/study notes: command wait loops are fixed polling with `udelay(100)` and small timeouts; devcmd1 error mapping only covers a short firmware errno table; resource discovery only accepts selected resource types and BAR0 mappings; devcmd2 queue-full and surprise-removal handling are explicit and worth tracing when debugging initialization failures.
