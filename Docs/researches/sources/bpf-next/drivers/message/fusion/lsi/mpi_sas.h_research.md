# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_sas.h

Source group: `group-002280-82b6118864cc`
Grouped report: `Docs/researches/groups/group-002280-82b6118864cc_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_sas.h`
- Purpose: defines SAS-specific passthrough and control messages plus shared SAS status/device-info enums.
- Important symbols: `MPI_SASSTATUS_*`, `MPI_SAS_DEVICE_INFO_*`, `MSG_SMP_PASSTHROUGH_REQUEST/REPLY`, `MSG_SATA_PASSTHROUGH_REQUEST/REPLY`, and `MSG_SAS_IOUNIT_CONTROL_REQUEST/REPLY` with `MPI_SAS_OP_*`.
- Dependencies: common MPI scalar types plus `SGE_SIMPLE_UNION`. `DevHandle`, `SASAddress`, and `IOCLogInfo` tie this file to IOC/event/config data defined elsewhere.
- Integration role: low-level control path for direct SMP and SATA tunneling over SAS, plus IOC operations such as link resets, primitive transmission, full rediscovery, device removal, and IOC parameter setting.
- Risks: passthrough request flags determine transport semantics; wrong combinations can change command type (`PIO`, `DMA`, `PACKET`, reset). `MSG_SAS_IOUNIT_CONTROL_REQUEST` multiplexes many operations into one layout, so field relevance depends on `Operation`.
- Study notes: `DeviceInfo` bit definitions are shared vocabulary used beyond this file, especially in SAS event data. The connection-rate enums match the PHY/link-rate style used in IOC event payloads.
