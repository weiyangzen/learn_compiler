## `sources/bpf-next/drivers/message/fusion/lsi/mpi_cnfg.h`
Purpose: master MPI configuration/management ABI header for LSI Fusion devices. It defines the generic config message wire format (`MSG_CONFIG`, `MSG_CONFIG_REPLY`), page headers, page type/address encodings, and a large catalog of config page structs spanning manufacturing, IOC/IO unit, BIOS, SCSI, FC, RAID, LAN, inband, SAS, enclosure, and log pages.

Important symbols/configuration:
- Core headers: `CONFIG_PAGE_HEADER`, `CONFIG_EXTENDED_PAGE_HEADER`, `ConfigPageHeaderUnion`.
- Page classification: `MPI_CONFIG_PAGETYPE_*`, `MPI_CONFIG_EXTPAGETYPE_*`, `MPI_CONFIG_PAGEATTR_*`, `MPI_CONFIG_TYPENUM_MASK`.
- Page addressing ABI: `MPI_*_PGAD_*` masks/shifts for SCSI/FC/SAS/enclosure/physdisk addressing. These are central for encoding `PageAddress` in `MSG_CONFIG`.
- Request/reply verbs: `MPI_CONFIG_ACTION_PAGE_*`.
- Many pages are variable-length via `[] __counted_by(...)` or compile-time fallback macros like `MPI_MAN_PAGE_2_HW_SETTINGS_WORDS`, `MPI_IOC_PAGE_5_HOT_SPARE_MAX`, `MPI_LOG_0_NUM_LOG_ENTRIES`; callers are explicitly told to trust runtime `Header.PageLength`/count fields instead of compile-time maxima.
- Per-page version constants (`MPI_*_PAGEVERSION`) are ABI selectors; several pages also define dense bitfields for flags/settings/status that firmware and driver must interpret identically.

Dependencies:
- Relies on external fixed-width MPI types/macros such as `U8/U16/U32/U64`, `MPI_POINTER`, `SGE_IO_UNION`, `SGE_SIMPLE_UNION`, `MPI_VERSION_FORMAT`, and protocol constants like `MPI_PORTFACTS_PROTOCOL_*`.
- SAS comments explicitly defer some value decoding to `mpi_sas.h`; this file only provides the page shells and some local bit definitions.

Integration role:
- This is the schema layer for config-page transactions used by the Fusion message-passing driver stack. Other code will compose `MSG_CONFIG`, choose a page type/number/address, DMA a page buffer through an SGE, and interpret returned structs according to page version and runtime length.
- It also bridges multiple transport domains under one API: legacy SCSI/FC/LAN plus newer SAS/RAID/enclosure/log pages.

Risks:
- Layout sensitivity is high: comments document byte offsets, but there is no packing attribute here, so ABI correctness depends on the shared typedef model and compiler layout assumptions.
- Duplicate/versioned semantics are easy to misuse: e.g. similar bit names across SCSI/FC/SAS pages are not interchangeable.
- Variable-length pages are a common footgun; many structs only model the prefix, and incorrect reliance on default `*_MAX` macros would truncate real firmware data.
- Some fields appear typo-prone or legacy-constrained (`PrevBootDeviceForm` comment shares offset `1Ch`; `Reseverved2` typo in FC Port 10 base SFP data). These are likely wire-ABI artifacts and should not be “cleaned up” casually.

Study notes:
- Start with `MSG_CONFIG`, page headers, page type/address macros, then the page family relevant to the device class.
- Treat each page struct as firmware ABI, not ordinary C data modeling.
- The long version history is useful context: it shows which pages/flags were extended over time, especially for SAS/RAID features.

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_fc.h`
Purpose: Fibre Channel direct-access message ABI header. It defines FC-side request/reply formats for link-service buffer posting, link-service responses, extended link-service sends, FC aborts, common transport sends, and primitive sends.

Important symbols/configuration:
- Receive path: `MSG_LINK_SERVICE_BUFFER_POST_REQUEST` posts buffers via `SGE_TRANS_SIMPLE_UNION`; `MSG_LINK_SERVICE_BUFFER_POST_REPLY` returns FC frame metadata (`Rctl_Did`, `Csctl_Sid`, `Type_Fctl`, sequence/exchange IDs, `WWNFORMAT`).
- Transmit/response path: `MSG_LINK_SERVICE_RSP_REQUEST/REPLY`, `MSG_EXLINK_SERVICE_SEND_REQUEST/REPLY`, `MSG_FC_COMMON_TRANSPORT_SEND_REQUEST/REPLY`, `MSG_FC_PRIMITIVE_SEND_REQUEST/REPLY`.
- Abort path: `MSG_FC_ABORT_REQUEST/REPLY` with `FC_ABORT_TYPE_*` selecting whether to cancel buffers or outstanding send requests.
- Bitfield helpers unpack composite FC header words: `MPI_FC_DID_*`, `MPI_FC_RCTL_*`, `MPI_FC_SID_*`, `MPI_FC_FCTL_*`, `MPI_FC_TYPE_*`.
- Legacy compatibility is preserved with obsolete aliases like `FCP_TARGET_*`, suggesting older consumers may still compile against this header.

Dependencies:
- Depends on shared MPI scalar types, `MPI_POINTER`, and SGE types (`SGE_SIMPLE_UNION`, `SGE_TRANS_SIMPLE_UNION`).
- Assumes generic MPI message header conventions (`Function`, `MsgFlags`, `MsgContext`, `IOCStatus`, `IOCLogInfo`) defined elsewhere in the messaging stack.

Integration role:
- Sits beside the generic MPI transport as the FC-specialized command set for firmware interactions that are more frame-oriented than ordinary SCSI initiator I/O.
- Complements `mpi_cnfg.h` FC config pages: config headers describe FC port/device state, while this file defines active FC message traffic and control operations.

Risks:
- Several request words multiplex message flags with FC addressing (`MsgFlags_Did`), so incorrect masking/shifting will silently target the wrong destination or corrupt flags.
- Old and new symbol names coexist; maintenance code can accidentally mix obsolete aliases with current ones.
- Wire-layout correctness is critical because these structures encode exchange identifiers, sequence counts, and FC header fragments directly.

Study notes:
- Read this as an FC message vocabulary, not a full FC protocol implementation.
- The most reusable decoding helpers are the DID/SID/RCTL/FCTL/TYPE masks and the abort/send flag definitions.
- `AliasIndex` support appears on send paths, tying this header back to FC alias configuration pages in `mpi_cnfg.h`.

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_init.h`
Purpose: initiator-mode I/O/control ABI header. It defines SCSI I/O requests/replies, extended “SCSI IO 32” requests with EEDP and alternate addressing, SCSI task management messages, and SCSI enclosure processor (SEP) control messages.

Important symbols/configuration:
- Basic I/O: `MSG_SCSI_IO_REQUEST` / `MSG_SCSI_IO_REPLY`.
- Control/data semantics are encoded through `MPI_SCSIIO_CONTROL_*` and `MPI_SCSIIO_MSGFLGS_*`: direction, extra CDB length, task attribute, task-management overlay bits, sense buffer placement/width.
- Reply interpretation relies on `MPI_SCSI_STATUS_*`, `MPI_SCSI_STATE_*`, and `MPI_SCSI_RSP_INFO_*`.
- Extended I/O: `MSG_SCSI_IO32_REQUEST` / `MSG_SCSIIO32_IO_REPLY` add port-based addressing, 32-byte CDB support, bidirectional lengths, EEDP tags/masks/block size, alternate device addressing (`SCSIID` vs `WWID`), and SGL offsets.
- Task management: `MSG_SCSI_TASK_MGMT` / `_REPLY` with `MPI_SCSITASKMGMT_TASKTYPE_*`, response codes, and msgflag options such as `DO_NOT_SEND_TASK_IU` and reset behavior selectors.
- SEP control: `MSG_SEP_REQUEST` / `_REPLY` manage slot LEDs/status/fault semantics with a large slot-status bitfield set and alternate enclosure-slot vs bus/target addressing.

Dependencies:
- Uses shared MPI types/macros and `SGE_IO_UNION` / `SGE_SIMPLE_UNION`.
- Assumes `Function`, `MsgContext`, `IOCStatus`, and bus/target/LUN conventions are defined consistently across the larger MPI stack.

Integration role:
- This is the active data-plane header for initiator-mode firmware commands: normal SCSI reads/writes, error/sense handling, task abort/reset flows, and enclosure sideband control.
- `MSG_SCSI_IO32_REQUEST` is the most feature-rich path and likely the bridge to protection-information capable devices.

Risks:
- `Control` fields overload many behaviors into masks/shifts; mixing task-management bits with data-direction or CDB length would produce malformed firmware requests.
- LUN fields are raw 8-byte arrays plus helper masks, so higher-level code must serialize hierarchical LUN addressing correctly.
- SCSI IO32 is easy to misuse: `Flags`, `MsgFlags`, EEDP fields, bidirectional lengths, and SGLOffset bytes all interact, and the unioned CDB/SGE area changes meaning based on flags.
- SEP slot status uses separate request vs reply bit names with overlapping values; treating them as identical semantics would be sloppy.

Study notes:
- For ordinary initiator flows, focus first on `MSG_SCSI_IO_REQUEST/REPLY` and their control/status macros.
- Study `MSG_SCSI_IO32_REQUEST` separately as a newer ABI tier with substantially different addressing and data-protection support.
- Task management and SEP messages are control-plane adjuncts; they share the same MPI message framing style but target very different firmware subsystems.
