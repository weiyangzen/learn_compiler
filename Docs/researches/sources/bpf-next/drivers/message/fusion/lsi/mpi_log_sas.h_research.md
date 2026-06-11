# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_log_sas.h

Source group: `group-002280-82b6118864cc`
Grouped report: `Docs/researches/groups/group-002280-82b6118864cc_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_log_sas.h`
- Purpose: defines SAS-family `IOCLogInfo` bit layout and a large set of originator/code/subcode constants for IOP, port layer, and integrated RAID firmware paths.
- Important symbols: originator masks (`IOC_LOGINFO_ORIGINATOR_*`), code mask/shift, IOP error families like `IOP_LOGINFO_CODE_FWUPLOAD_*`, PL transport/open/config/reset codes, IR RAID/compatibility/device-FW-update codes, and convenience prefixes `IOC_LOGINFO_PREFIX_*`.
- Dependencies: depends on `MPI_IOCLOGINFO_TYPE_SAS` and `MPI_IOCLOGINFO_TYPE_SHIFT`, which are not visible here, so this file is only a partial decoder layer.
- Integration role: companion to `IOCLogInfo` fields in IOC/SAS/RAID replies; especially relevant to firmware upload, SAS discovery/open failures, enclosure management, and IR actions.
- Risks: many constants are composed hierarchically by OR-ing prefixes and subcodes; misuse can produce ambiguous values. There are duplicated semantic names for older/newer open-failure subcodes, so readers should distinguish full-code constants from low subcode fragments.
- Study notes: decode order is: type nibble, originator nibble, code byte, then low 16-bit detail. `SAS_LOGINFO_MASK` and `SAS_LOGINFO_NEXUS_LOSS` suggest common fast-path checks before full decoding.
