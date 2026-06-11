## `sources/bpf-next/drivers/message/fusion/lsi/mpi_ioc.h`
- Purpose: primary MPI control-plane header for IOC init/facts, port facts/enable, asynchronous events, and firmware download/upload message formats. It is the core wire-layout contract between host driver and LSI IOC firmware.
- Important symbols: `MSG_IOC_INIT`, `MSG_IOC_FACTS_REPLY`, `MSG_PORT_FACTS[_REPLY]`, `MSG_EVENT_NOTIFY[_REPLY]`, many `EVENT_DATA_*` payload structs, `MSG_FW_DOWNLOAD[_REPLY]`, `MSG_FW_UPLOAD[_REPLY]`, `MPI_FW_HEADER`, and `MPI_EXT_IMAGE_HEADER`. Capability and reason-code defines are extensive and encode firmware/feature discovery.
- Dependencies: relies on fixed-width aliases like `U8/U16/U32/U64` and `MPI_POINTER`; also on scatter-gather types such as `SGE_SIMPLE_UNION`, `SGE_MPI_UNION`, `SGE_IO_UNION` that are not visible here. Flexible-array style payloads appear in `MSG_EVENT_NOTIFY_REPLY::Data[]`.
- Integration role: every higher-level transport/path in this directory depends on these common IOC status, event, and firmware mechanisms. `IOCLogInfo` values defined elsewhere are consumed by the reply structs here.
- Risks: strict struct packing/order matters; several comments/offset annotations visibly drift from field order in places, so consumers should trust the actual declaration order, not offset comments. `U64` fields are protocol words, not necessarily native `uint64_t`. Many obsolete/reserved fields remain for backward compatibility, which raises version-skew risk.
- Study notes: map event IDs to the corresponding `EVENT_DATA_*` struct; track `IOCCapabilities`, `IOCExceptions`, and firmware image type enums since they gate supported operations. `MPI_FW_HEADER` is effectively an on-flash binary header schema.

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_lan.h`
- Purpose: defines MPI LAN send/receive/reset request/reply messages plus reply-context bitfield helpers for LAN-capable IOC firmware.
- Important symbols: `MSG_LAN_SEND_REQUEST/REPLY`, `MSG_LAN_RECEIVE_POST_REQUEST/REPLY`, `MSG_LAN_RESET_REQUEST/REPLY`, and the `GET_/SET_` macros for packet length, bucket context, buffer context, and reply form.
- Dependencies: uses `U8/U16/U32`, `MPI_POINTER`, and `SGE_MPI_UNION`; assumes MPI function/opcode definitions exist elsewhere.
- Integration role: this is a specialized transport-side extension of the generic MPI message framework. `BufferContext` and `BucketContext` values are meant to round-trip through firmware replies so the driver can recover posted receive buffers.
- Risks: `SG_List[1]` and `BucketContext[1]` are classic variable-length tails, so allocation/sizing must be manual. The reply-context macros mutate packed integers directly; callers must avoid sign/width mistakes and preserve unrelated bits.
- Study notes: `LAN_REPLY_FORM_*` is the main discriminator for how a context word should be decoded. The file is small and mostly ABI definitions rather than logic.

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_log_fc.h`
- Purpose: enumerates Fibre Channel-specific `IOCLogInfo` values returned in generic MPI replies.
- Important symbols: `MpiIocLogInfoFc_t` enum, grouped by subclass prefixes such as initiator (`0x20000000`), target (`0x21000000`), LAN (`0x22000000`), link (`0x24000000`), invalid-field (`0x26000000`), and state-change (`0x27000000`).
- Dependencies: no structs here; it plugs into reply fields like `IOCLogInfo` declared in other headers.
- Integration role: decoder table for firmware-originated failure/status reporting on FC controllers. Consumers can classify failures by the encoded subclass nibble and low 24-bit detail.
- Risks: values are wire/API constants, so order and numeric stability matter. Comments say new codes should be appended to preserve firmware compatibility.
- Study notes: the header documents the 32-bit encoding scheme clearly; use it as the reference when interpreting FC `IOCLogInfo` instead of inferring from raw hex.

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_log_sas.h`
- Purpose: defines SAS-family `IOCLogInfo` bit layout and a large set of originator/code/subcode constants for IOP, port layer, and integrated RAID firmware paths.
- Important symbols: originator masks (`IOC_LOGINFO_ORIGINATOR_*`), code mask/shift, IOP error families like `IOP_LOGINFO_CODE_FWUPLOAD_*`, PL transport/open/config/reset codes, IR RAID/compatibility/device-FW-update codes, and convenience prefixes `IOC_LOGINFO_PREFIX_*`.
- Dependencies: depends on `MPI_IOCLOGINFO_TYPE_SAS` and `MPI_IOCLOGINFO_TYPE_SHIFT`, which are not visible here, so this file is only a partial decoder layer.
- Integration role: companion to `IOCLogInfo` fields in IOC/SAS/RAID replies; especially relevant to firmware upload, SAS discovery/open failures, enclosure management, and IR actions.
- Risks: many constants are composed hierarchically by OR-ing prefixes and subcodes; misuse can produce ambiguous values. There are duplicated semantic names for older/newer open-failure subcodes, so readers should distinguish full-code constants from low subcode fragments.
- Study notes: decode order is: type nibble, originator nibble, code byte, then low 16-bit detail. `SAS_LOGINFO_MASK` and `SAS_LOGINFO_NEXUS_LOSS` suggest common fast-path checks before full decoding.

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_raid.h`
- Purpose: defines Integrated RAID action messages, RAID passthrough SCSI I/O, and a mailbox command path.
- Important symbols: `MSG_RAID_ACTION_REQUEST/REPLY`, action enums (`MPI_RAID_ACTION_*`), action-data flag/mask defines, `MPI_RAID_VOL_INDICATOR`, `MSG_SCSI_IO_RAID_PT_REQUEST/REPLY`, and `MSG_MAILBOX_REQUEST/REPLY`.
- Dependencies: uses common scalar types and scatter-gather unions `SGE_SIMPLE_UNION`/`SGE_IO_UNION`; `IOCLogInfo` interpretation can come from SAS log headers for IR-originated errors.
- Integration role: operational control surface for creating/deleting/enabling volumes, changing rates/settings, taking physdisks online/offline, and device firmware update mode. RAID passthrough bridges normal SCSI framing to a specific physical disk behind a RAID abstraction.
- Risks: `ActionDataWord` is overloaded by action type, so callers must pair each action with the correct bit semantics. Status comes from both `ActionStatus` and `IOCStatus`; treating only one as authoritative would lose detail.
- Study notes: the file is mostly command ABI, not RAID metadata layout. `MSG_MAILBOX_*` looks like a generic escape hatch for firmware-specific commands and likely needs external command-format knowledge.

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_sas.h`
- Purpose: defines SAS-specific passthrough and control messages plus shared SAS status/device-info enums.
- Important symbols: `MPI_SASSTATUS_*`, `MPI_SAS_DEVICE_INFO_*`, `MSG_SMP_PASSTHROUGH_REQUEST/REPLY`, `MSG_SATA_PASSTHROUGH_REQUEST/REPLY`, and `MSG_SAS_IOUNIT_CONTROL_REQUEST/REPLY` with `MPI_SAS_OP_*`.
- Dependencies: common MPI scalar types plus `SGE_SIMPLE_UNION`. `DevHandle`, `SASAddress`, and `IOCLogInfo` tie this file to IOC/event/config data defined elsewhere.
- Integration role: low-level control path for direct SMP and SATA tunneling over SAS, plus IOC operations such as link resets, primitive transmission, full rediscovery, device removal, and IOC parameter setting.
- Risks: passthrough request flags determine transport semantics; wrong combinations can change command type (`PIO`, `DMA`, `PACKET`, reset). `MSG_SAS_IOUNIT_CONTROL_REQUEST` multiplexes many operations into one layout, so field relevance depends on `Operation`.
- Study notes: `DeviceInfo` bit definitions are shared vocabulary used beyond this file, especially in SAS event data. The connection-rate enums match the PHY/link-rate style used in IOC event payloads.

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_targ.h`
- Purpose: target-mode ABI for posting command buffers, receiving target commands, moving data/status, and aborting target-side I/O across SPI/FCP/SSP transports.
- Important symbols: command buffer descriptors and post requests, protocol-specific command/status buffer structs (`MPI_TARGET_FCP_CMD_BUFFER`, `MPI_TARGET_SCSI_SPI_CMD_BUFFER`, `MPI_TARGET_SSP_CMD_BUFFER`, `MPI_TARGET_*_RSP_*`), `MSG_TARGET_ASSIST_REQUEST`, `MSG_TARGET_ASSIST_EXT_REQUEST`, `MSG_TARGET_STATUS_SEND_REQUEST`, `MSG_TARGET_MODE_ABORT[_REPLY]`, plus context-word encode/decode macros.
- Dependencies: common scalar types and `SGE_SIMPLE_UNION`/`SGE_IO_UNION`; relies heavily on `ReplyWord`/context values defined by firmware. Endianness notes are embedded for FCP/SPI/SSP response payload layouts.
- Integration role: this is the target-mode half of the MPI stack, complementing initiator/IOC control headers. It defines how firmware-owned command slots are posted and later referenced by queue tags, I/O indexes, and reply words.
- Risks: several structures are protocol-wire overlays with endian caveats; using native integer interpretation blindly is unsafe. There are obsolete MPI v1.0/v1.2 compatibility macros and parallel “base/list” posting paths, increasing maintenance complexity.
- Study notes: understand the lifecycle: post command buffers -> receive command via reply/context -> assist data transfer/status -> optionally repost or abort. The context packing macros are important because target mode identifies work through packed integers rather than richer structs.

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_tool.h`
- Purpose: toolbox/maintenance ABI for flash cleaning, memory moves, diagnostic uploads, ISTWI access, FC management, beacon control, and diagnostic buffer post/release.
- Important symbols: tool selector constants (`MPI_TOOLBOX_*`), generic `MSG_TOOLBOX_REPLY`, tool-specific request structs, `DIAG_DATA_UPLOAD_HEADER`, FC management action-info union, beacon flags, and diagnostic buffer type constants.
- Dependencies: uses common scalar types, `MPI_POINTER`, and scatter-gather types. Tool replies report generic `IOCStatus`/`IOCLogInfo` just like other MPI paths.
- Integration role: maintenance and service interface rather than normal I/O path. It exposes firmware housekeeping and debug capabilities that other headers only reference indirectly via capabilities bits such as diagnostic trace/snapshot/extended buffer support.
- Risks: several tools operate on persistent storage (`FLASH`, `BOOTLOADER`, manufacturing pages), so incorrect flag use is destructive. Like other headers, many requests are thin envelopes around opaque payloads carried by SGEs.
- Study notes: `MSG_DIAG_BUFFER_POST_REQUEST` and `MSG_DIAG_RELEASE_REQUEST` look especially relevant to host-side tracing support. FC management uses a tagged union pattern where `Action` selects the valid `ActionInfo` view.

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_type.h`
- Purpose: foundational type header for the whole MPI header set.
- Important symbols: `MPI_POINTER`, signed/unsigned aliases `S8/U8/S16/U16/S32/U32`, manual two-word `S64`/`U64` structs, and pointer typedefs `PS8`..`PU64`.
- Dependencies: assumes `int32_t` and `u_int32_t` are already available from prior includes; that requirement is not satisfied in this file itself.
- Integration role: every other header here depends on these typedefs for stable on-wire field widths and the optional pointer-qualifier abstraction.
- Risks: `U64`/`S64` are structs, not native 64-bit integers, which is easy to misuse in arithmetic or layout assumptions. Use of `u_int32_t` is non-standard compared with `uint32_t`, so portability depends on upstream headers/platform typedefs.
- Study notes: this file explains why many protocol structs model 64-bit quantities as `{ Low, High }` pairs. `MPI_POINTER` exists for old near/far-pointer environments but now mainly preserves source compatibility.
