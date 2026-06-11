# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_base.h

Source group: `group-003243-341069f0a31d`
Grouped report: `Docs/researches/groups/group-003243-341069f0a31d_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_base.h`

Defines the core ABI and shared driver contract for the `mpt3sas`/`mpt2sas` SCSI HBA driver: firmware-facing constants, device/topology data structures, adapter state, callback types, and cross-module function prototypes. This header is the structural center of the driver subset.

Important symbols/configuration:
- Driver/version identity: `MPT3SAS_DRIVER_VERSION`, `MPT2SAS_DRIVER_VERSION`, branding/SSDID tables for Intel/Dell/Cisco/HP OEM boards.
- Queue/depth tuning: `MPT3SAS_SG_DEPTH`, `MPT3SAS_SATA_QUEUE_DEPTH`, `MPT3SAS_SAS_QUEUE_DEPTH`, `MPT3SAS_NVME_QUEUE_DEPTH`, `MPT3SAS_KDUMP_SCSI_IO_DEPTH`, `MPT3SAS_HIGH_IOPS_REPLY_QUEUES`.
- Timeout/config knobs: coredump/time-sync constants, NVMe abort timeout bounds, shutdown timeout, combined reply queue constants.
- Command lifecycle flags: `MPT3_CMD_*` drive internal command state machines shared by config/control/reset paths.
- Trigger/diag support: `htb_rel_query`, trigger page structs, diag buffer flags, `MPT_DRV_SUPPORT_BITMAP_*`, `MPT_DRV_INTERNAL_FIRST_PE_ISSUED`.

Key data structures:
- Device model: `MPT3SAS_TARGET`, `MPT3SAS_DEVICE`, `_sas_device`, `_pcie_device`, `_raid_device`, `_boot_device`.
- Topology model: `_sas_port`, `_sas_phy`, `_sas_node`, `_enclosure_node`, `virtual_phy`, `hba_port`.
- Queue/tracker model: `pcie_sg_list`, `chain_tracker`, `chain_lookup`, `scsiio_tracker`, `request_tracker`, `adapter_reply_queue`, `io_uring_poll_queue`.
- Firmware facts/config cache: `mpt3sas_facts`, `mpt3sas_port_facts`, manufacturing page 10/11 structs.
- Adapter-wide state: `struct MPT3SAS_ADAPTER` aggregates PCI/MMIO handles, workqueues, lists, DMA pools, reply queues, callback indices, cached config pages, diag buffers, transport state, and function-pointer dispatch for SG building and SMID posting.

Dependencies:
- MPI/MPT firmware protocol headers: `mpi2*.h` define request/reply/config page layouts and constants.
- Linux kernel/SCSI transport APIs: `scsi_host`, `scsi_target`, `sas_rphy`, `irq_poll`, `pci_dev`, DMA pool types, workqueues, locks, `kref`.
- Local modules: debug, trigger diagnostics/pages, and cross-module APIs in base/scsih/config/ctl/transport code.

Integration role:
- Other compilation units include this header to share the same object layouts and callback signatures. `mpt3sas_config.c` uses `MPT3SAS_ADAPTER`, `_internal_cmd`, SG builder pointers, and the exported base/config APIs declared here.
- Function pointers in `MPT3SAS_ADAPTER` abstract hardware generation differences: MPI vs IEEE SGs, NVMe PRP construction, register reads, MSI-X queue selection, and request descriptor posting.
- The prototypes split the driver into subsystems: base lifecycle/reset, SCSI host integration, config-page access, transport/SAS topology, ioctl/control, debugfs, and trigger handling.

Risks:
- This header is heavily stateful: many locks/lists/flags must be kept coherent across interrupt, workqueue, and reset contexts.
- Large shared structs such as `MPT3SAS_ADAPTER` are effectively ABI inside the driver; field ordering/semantics matter across modules.
- Several fields represent firmware-owned or DMA-backed memory. Mis-sized buffers, wrong queue depths, or stale SMID bookkeeping would likely corrupt firmware communication.
- Reference counting for `_sas_device` and `_pcie_device` is explicit; callers must pair `*_get`/`*_put` correctly.
- There is visible duplication/legacy accretion (`MPT3SAS_COREDUMP_LOOP_DONE` defined twice, very large mixed-responsibility adapter struct), which increases maintenance risk.

Study notes:
- Read this header as the driver map: first understand `MPT3SAS_ADAPTER`, then the request/reply tracker structs, then the topology/device structs.
- Separate “firmware protocol objects” from “OS-facing objects”: MPI structs come from included headers; this file wraps them in Linux driver state.
- The callback indices (`*_cb_idx`) and `MPT_CALLBACK` mechanism are central to how completions are demultiplexed.
