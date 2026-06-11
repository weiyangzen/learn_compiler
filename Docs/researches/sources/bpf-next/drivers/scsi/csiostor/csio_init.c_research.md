# Research: sources/bpf-next/drivers/scsi/csiostor/csio_init.c

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_init.c`
- Purpose: driver/module entry point and PCI lifecycle manager. It handles debugfs setup, PCI enable/disable, hardware object allocation/free, queue/resource provisioning, SCSI host instantiation, probe/remove, and PCI error recovery.
- Important symbols/logic: `csio_mem_read()` and `csio_add_debugfs_mem()` expose adapter memory through debugfs; `csio_pci_init()` sets MMIO regions, bus mastering, and DMA masks; `csio_config_queues()` allocates ingress/egress queues and requests IRQs; `csio_hw_alloc()` maps BAR0 and initializes `csio_hw`; `csio_probe_one()` performs end-to-end bring-up; `csio_remove_one()` and PCI AER callbacks coordinate orderly teardown/recovery.
- Dependencies: Linux PCI, debugfs, SCSI transport, FC transport attach/release, hardware APIs from `csio_hw.h`, queue APIs from WR code, and lnode lifecycle helpers.
- Integration role: this is the control-plane spine tying Linux device model events to Chelsio hardware state and the driver’s FC/SCSI object graph.
- Risks: teardown paths are complex and manually staged; failures after partial bring-up can leak conceptual state if not all queues/hosts/lnodes are in sync. Several flows block/unblock SCSI requests around hardware stop/start and assume lock ordering is correct. `probe` continuing in “debug mode” on `-EINVAL` from `csio_hw_start()` is notable behavior.
- Study notes: read `csio_probe_one()` and `csio_hw_alloc()` together, then the mirrored cleanup in `csio_remove_one()` and error labels. That gives the clearest high-level picture of object ownership.
