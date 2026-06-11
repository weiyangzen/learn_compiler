# Research: sources/bpf-next/include/uapi/scsi/scsi_bsg_mpi3mr.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/scsi/scsi_bsg_mpi3mr.h`
- Purpose: Broadcom MPI3 Storage Controller BSG UAPI for driver-specific management, MPI passthrough, NVMe encapsulation, task management, log/PEL collection, and host diagnostic buffer control.
- Important symbols/config: driver/API versioning (`MPI3MR_IOCTL_VERSION`, `MPI3MR_APP_DEFAULT_TIMEOUT`), command class enum `command`, many opcode macros (`MPI3MR_DRVBSG_OPCODE_*`), generic packet wrappers `mpi3mr_bsg_drv_cmd`, `mpi3mr_bsg_mptcmd`, `mpi3mr_bsg_packet`, plus many fixed-layout reply/request structs for adapter info, targets, logs, HDB, NVMe encapsulated requests, and task management.
- Dependencies: only `<linux/types.h>`. Fields heavily use little-endian explicit types (`__le16/__le32`) for firmware-facing layouts.
- Integration role: vendor/controller-specific control ABI layered on top of SCSI BSG for management utilities and low-level diagnostic/admin paths that do not fit generic SCSI ioctl models.
- Risks: many “variable length array as `[1]`” legacy patterns (`dmi[1]`, `entry[1]`, `buf_entry[1]`) require external size discipline. Bitfields in `mpi3mr_bsg_in_adpinfo` (`pci_dev:5`, `pci_func:3`, `pci_bus:8`) are ABI-sensitive and compiler/layout-sensitive. There is a large constant space of magic values that must match driver/firmware exactly.
- Study notes: read it in layers: generic BSG envelope, driver opcodes, passthrough buffer descriptors, then protocol-specific payloads (NVMe/task-mgmt/PEL/HDB). This header is mostly ABI schema, not algorithmic logic.
