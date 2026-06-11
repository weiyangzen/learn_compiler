# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_ioc.h

Source group: `group-003241-90d907e4c2d4`
Grouped report: `Docs/researches/groups/group-003241-90d907e4c2d4_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_ioc.h`
- Purpose: primary wire-format header for the mpt3sas MPI control plane. It defines IOC bring-up (`MPI2_IOC_INIT_*`), capability discovery (`MPI2_IOC_FACTS_*`), port control, async event subscription/ack, firmware download/upload, power management, MPI 2.6 IO unit control, and newer MCTP passthrough messages.
- Important symbols/configuration: `MPI2_IOC_INIT_REQUEST` exposes queue base addresses/depths, page size, MSI-X count, and `ConfigurationFlags` such as `MPI26_IOCINIT_CFGFLAGS_NVME_SGL_FORMAT` and `MPI26_IOCINIT_CFGFLAGS_COREDUMP_ENABLE`. `MPI2_IOC_FACTS_REPLY` is the main capability map via `IOCCapabilities`, `ProtocolFlags`, queue depth limits, handle ranges, and firmware version.
- Event model: `MPI2_EVENT_NOTIFICATION_REQUEST/REPLY` plus a large event enum set tie firmware async behavior to typed payloads. Visible payload families cover SAS, integrated RAID, GPIO/temp/host message, power state, PCIe status/topology/enumeration, active cable exceptions, and discovery errors. Several payloads use flexible arrays (`EventData[]`, `ConfigElement[]`, `PHY[]`, `PortEntry[]`) and require runtime length checks.
- Dependencies: relies on base endian types from `mpi2_type.h`, SGE unions such as `MPI2_MPI_SGE_UNION` and `MPI25_SGE_IO_UNION`, `MPI2_VERSION_UNION`, and many externally defined enums/bitfields referenced in comments from `mpi2_cnfg.h` and related image/config headers.
- Integration role: this is the central ABI contract between the Linux driver and controller firmware. Other headers in this subset specialize SAS, PCIe/NVMe, RAID, and tools, but IOC/event/fw lifecycle coordination is rooted here.
- Risks: heavy MPI-version multiplexing (`MPI2`/`MPI25`/`MPI26`) makes using the wrong struct or SGE flavor an ABI bug. Many fields are reserved or obsolete but still layout-significant. Flexible-array payloads, image size/offset fields, and ack-required events need strict bounds handling. There are duplicate aliases and compatibility names by design, which helps firmware coverage but complicates code review.
- Study notes: read this as a protocol progression: `IOCInit` -> `IOCFacts` -> `PortFacts/PortEnable` -> `EventNotification/EventAck`; separate that from maintenance paths (`FW_DOWNLOAD`, `FW_UPLOAD`, `PWR_MGMT_CONTROL`, `IOUNIT_CONTROL`, `MCTP_PASSTHROUGH`).
