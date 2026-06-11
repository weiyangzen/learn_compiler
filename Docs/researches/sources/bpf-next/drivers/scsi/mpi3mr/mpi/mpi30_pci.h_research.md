# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_pci.h

Source group: `group-003236-c4e91708a75d`
Grouped report: `Docs/researches/groups/group-003236-c4e91708a75d_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_pci.h`
- Purpose: small NVMe/PCIe adjunct header defining flags used with MPI3 NVMe encapsulated commands.
- Important symbols/config: `MPI3_NVME_FLAGS_FORCE_ADMIN_ERR_REPLY_*`, `MPI3_NVME_FLAGS_SUBMISSIONQ_*`, and the guard macro `MPI3_NVME_ENCAP_CMD_MAX`.
- Dependencies: no structs here; it supplements request layouts defined elsewhere.
- Integration role: consumed by NVMe pass-through/request-building logic to decide whether an encapsulated command targets admin vs I/O submission queues and how admin error replies are forced.
- Risks: this file is partial by design; it only carries flag bits, so users must pair it with the actual NVMe encapsulated request definition from another header.
- Study notes: read it alongside the NVMe pass-through code in `mpi3mr_app.c`, where queue-format and data-format handling are implemented.
