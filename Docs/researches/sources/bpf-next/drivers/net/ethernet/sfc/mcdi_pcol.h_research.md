# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h/chunk-457a7fe7fe2a-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h/chunk-457a7fe7fe2a-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h/chunk-457a7fe7fe2a-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h/chunk-457a7fe7fe2a-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h/chunk-457a7fe7fe2a-00005-of-00006_research.md` |
| 6 | 1310720-1383302 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h/chunk-457a7fe7fe2a-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-457a7fe7fe2a-00001-of-00006`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

This chunk is the start of a large Solarflare/Xilinx SFC NIC Management Controller Diagnostic Interface protocol header. It is ABI-style C preprocessor data: command IDs, message lengths, offsets, bit positions, enum values, and protocol constants used by driver code to construct and parse MCDI requests, responses, and firmware events.

Purpose and role:
- Defines MCDI protocol versioning, request header layout, event layout, shared-memory offsets, boot ROM vectors, error codes, firmware states, and many command payload schemas.
- Acts as a source-level ABI contract between Linux driver code and NIC firmware/management controller firmware.
- The visible chunk covers early/general commands such as `READ32`, `WRITE32`, `GET_BOOT_STATUS`, `GET_ASSERTS`, `LOG_CTRL`, `GET_VERSION`, `PTP`, board/PHY configuration, driver attach, reset, BIST, and loopback discovery.
- Later driver code will likely use these macros with generic packed-buffer helpers to read/write fields by byte offset and bit number.

Important symbols and configuration:
- `MCDI_PCOL_VERSION 2`, `MCDI_CTL_SDU_LEN_MAX_V1 0xfc`, `MCDI_CTL_SDU_LEN_MAX_V2 0x400`.
- `MCDI_HEADER_*` defines the 32-bit request/response header: command code, resync, data length, sequence, epoch/error/response flags, and extended flags such as `MCDI_HEADER_XFLAGS_EVREQ` and `MCDI_HEADER_XFLAGS_DBRET`.
- `MCDI_EVENT_*` defines the 8-byte event format and many event codes, including command completion, link changes, reboot, PTP, proxy authorization, dynamic sensors, descriptor proxy, and port/module change events.
- `MC_CMD_ERR_*` maps firmware errors to Linux/POSIX-like errno values plus Solarflare-specific ranges.
- `MC_CMD_*` command IDs are paired with `_IN_LEN`, `_OUT_LEN`, `_OFST`, `_LEN`, `_LBN`, `_WIDTH`, `_NUM`, and variable-length helper macros.
- `MC_CMD_0x*_PRIVILEGE_CTG` assigns privilege categories such as `SRIOV_CTG_GENERAL`, `SRIOV_CTG_ADMIN`, `SRIOV_CTG_INSECURE`, and `SRIOV_CTG_ADMIN_TSA_UNBOUND`; those category macros are not defined in this chunk.
- The MAE/table sections define hardware offload/table identifiers such as `MAE_FIELD_*`, `TABLE_ID_*`, and `TABLE_FIELD_ID_*`.

Dependencies:
- This file depends on external code knowing how to interpret `_OFST`, `_LEN`, `_LBN`, and `_WIDTH` macros; no accessor functions are visible in the chunk.
- Privilege category names are referenced but not defined here.
- Several comments refer to structures or commands outside the chunk, for example `MAE_LINK_ENDPOINT_SELECTOR`, `MC_CMD_CAPABILITIES`, `MC_CMD_GET_CAPABILITIES`, `MC_CMD_SET_MAC`, `MC_CMD_NVRAM_METADATA`, and many later command definitions.

Risks:
- This is binary protocol surface: changing numeric values, offsets, lengths, or bit positions can silently break driver/firmware compatibility.
- Many schemas have versioned variants (`GET_VERSION_V2` through `V5`, `GET_ASSERTS_OUT_V2/V3`, PTP V2 forms, loopback V2/V3). Callers must validate returned output length before reading newer fields.
- Several fields alias the same offset with different semantic names depending on time format, platform, or command variant; misuse can produce correct-looking but wrong decoded values.
- Variable-length macros rely on exact length arithmetic, e.g. `LEN(num)` and `*_NUM(len)`; malformed lengths can cause truncated or overread parsing if caller validation is weak.
- Some commands are explicitly insecure or admin-only, including memory read/write and UART/network string output.
- Comments note deprecated commands and fields; new code should prefer the replacement commands where visible, such as `ENTITY_RESET` over `PORT_RESET`.

Study notes:
- Treat this file as protocol schema, not normal implementation code.
- Read command blocks as: command ID, privilege category, input layout, output layout, then versioned alternatives.
- For event handling, start with `MCDI_EVENT_CODE_*`, then decode the `DATA` and `SRC/PTP_DATA` fields according to the code.
- For PTP, pay close attention to time format and capability discovery through `MC_CMD_PTP_OP_GET_ATTRIBUTES`; seconds/nanoseconds and major/minor encodings share offsets.
- For link/PHY features, distinguish legacy speed capability bitmasks from newer technology/FEC/AN type structures.
- For research beyond this chunk, the next useful files would be the driver MCDI helper/accessor implementation and callers that issue `MC_CMD_*` requests.

### Chunk 2: `chunk-457a7fe7fe2a-00002-of-00006`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

This chunk is a protocol-definition header for the Solarflare/Xilinx `sfc` driver’s MCDI control interface. It defines command IDs, privilege categories, request/response payload sizes, field offsets, bit positions, enum values, and variable-length message helpers for link, MAC, PHY, sensor, WoL, NVRAM, module, and network-port management.

Important symbols and layouts visible here include:

- Link control/state:
  - `MC_CMD_LINK_CTRL`, `MC_CMD_LINK_STATE`, legacy `MC_CMD_GET_LINK`, `MC_CMD_SET_LINK`.
  - `MC_CMD_ETH_TECH_*` enumerates Ethernet technologies up to 400G variants, plus `AUTO` and `NONE`.
  - `MC_CMD_LINK_STATUS_FLAGS_*` defines 64-bit diagnostic status bits for link, PMD, PMA, PCS, FEC, autonegotiation, and link training failures.
  - `MC_CMD_ETH_AN_FIELDS` is a fixed-size autonegotiation ability block: 128-bit tech mask, FEC masks, FEC request, pause mask.
  - `MC_CMD_LINK_STATE_OUT`, `_V2`, `_V3` extend link reporting with local AN support, explicit speed, and duplex.

- MAC configuration/statistics:
  - Legacy `MC_CMD_SET_MAC`, newer `MC_CMD_MAC_CTRL`/`MC_CMD_MAC_STATE`, and statistics commands `MC_CMD_MAC_STATS`, `MC_CMD_MAC_STATISTICS_DESCRIPTOR`, `MC_CMD_MAC_STATISTICS`, `MC_CMD_GET_NETPORT_STATISTICS`.
  - `MC_CMD_FCNTL_*` defines flow-control modes, including auto and QBB.
  - `MC_CMD_MAC_FLAGS`, `MC_CMD_TRANSMISSION_MODE`, and `MC_CMD_MAC_CONFIG_OPTIONS` describe modern selective MAC configuration.
  - Statistics are index-based and ABI-sensitive: legacy `MC_CMD_MAC_*` counters, later FEC/CTPIO/RXDP/link-toggle extensions, and newer descriptor-driven `MC_CMD_STAT_ID`/`MC_CMD_STAT_DESC` layouts.
  - DMA statistics use generation start/end markers to detect torn reads.

- PHY, module, and transceiver handling:
  - `MC_CMD_PHY_STATS`, `MC_CMD_GET_PHY_STATE`, `MC_CMD_GET_PHY_MEDIA_INFO`, `MC_CMD_GET_MODULE_DATA`, `MC_CMD_GET_TRANSCEIVER_PROPERTIES`, and `MC_CMD_GET_FIXED_PORT_PROPERTIES`.
  - Module data commands distinguish interpreted transceiver properties from raw EEPROM/module reads.
  - V2 module data adds aligned `MODULE_ADDR`, replacing the older bitfield-only `DEVADDR`.

- Sensors:
  - Legacy static sensor commands: `MC_CMD_SENSOR_INFO`, `MC_CMD_READ_SENSORS`.
  - Dynamic sensor model: `MC_CMD_DYNAMIC_SENSORS_LIST`, `GET_DESCRIPTIONS`, `GET_READINGS`.
  - Dynamic descriptions/readings mirror a `sensor_query SPHINX service` ABI per comments.
  - Sensor pagination uses bit 31 as a next-page flag for extended static sensor masks.

- NVRAM and firmware update:
  - `MC_CMD_NVRAM_TYPES`, `INFO`, `READ`, `WRITE`, `ERASE`, `UPDATE_START`, `UPDATE_FINISH`, `TEST`, `PARTITIONS`, `METADATA`.
  - V2/V3 update finish responses report secure validation result codes, pending background verification, reboot/power-cycle actions, and optional error string.
  - `NVRAM_PARTITION_TYPE_*` defines newer 16-bit partition IDs with aliases for MC/NMC, config partitions, FPGA, MUM/SUC, logs, bundle partitions, etc.; the chunk ends mid-enum.

- Port abstraction:
  - Modern port-handle commands include `MC_CMD_GET_ASSIGNED_PORT_HANDLE`, `MC_CMD_ENUM_PORTS`, port event-mask commands, and netport statistics.
  - `NET_PORT_HANDLE_DESC` encodes handle, type/properties, dynamic source, and a 40-byte ASCII label.
  - Several newer commands take a `PORT_HANDLE`, while older V2/V3 commands embed `MAE_LINK_ENDPOINT_SELECTOR`.

Dependencies and integration role:

- This file is consumed by driver code that builds and parses MCDI wire messages using exact byte offsets and bit positions.
- It depends on other protocol symbols not fully visible here, including `FEC_TYPE`, `AN_TYPE`, `MAE_LINK_ENDPOINT_SELECTOR`, `MC_CMD_GET_PHY_CFG_OUT/SUPPORTED_CAP`, capability bits, and SR-IOV privilege categories such as `SRIOV_CTG_LINK`, `GENERAL`, `ADMIN`, and `ADMIN_TSA_UNBOUND`.
- The header is ABI/binary-tooling critical: every `*_LEN`, `*_OFST`, `*_LBN`, `*_WIDTH`, and variable-length macro is part of the firmware-driver contract.

Risks and sharp edges:

- Many structures are versioned by appending fields; callers must select response variants by returned length and preserve compatibility with older firmware.
- Several masks use enum values as bit indices, not literal bit masks. Misusing `MC_CMD_ETH_TECH_*`, FEC, pause, link flags, or event enum values directly as masks would be wrong unless shifted.
- Variable-length macros have MCDI1 and MCDI2 maxima; buffer sizing must respect the transport in use.
- DMA statistics require zero-initialized buffers and generation-marker validation to avoid inconsistent reads.
- NVRAM update operations have locking, TSA-bound restrictions, background verification, and partition-specific write-size/erase constraints.
- Comments explicitly mark some fields as deprecated, fixed-size, ignored under some capability states, or valid only for specific hardware/firmware families.

Study notes:

- Treat this chunk as a protocol schema, not executable logic.
- For driver changes, start from the command family: legacy link/MAC commands coexist with newer port-handle-based commands.
- When adding support for a field, verify whether it is value enum, bitshift enum, or bitmask enum.
- For stats, prefer descriptor-driven commands where available; legacy fixed indexes are tightly coupled to historical buffer sizes.
- For NVRAM and firmware update paths, preserve the exact start/read-write-erase/finish sequencing and surface V2/V3 verify results rather than collapsing them to generic failure.

### Chunk 3: `chunk-457a7fe7fe2a-00003-of-00006`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

Partial view of a generated protocol header defining Solarflare/Xilinx SFC MCDI firmware ABI constants. It maps command IDs, request/response message lengths, byte offsets, bit positions, field widths, and enum values used by driver code to construct mailbox commands and parse firmware responses.

Important visible areas:

- NVRAM/licensing structures: partition type constants for bundle, SUC, SoC, bootloader, recovery/FPT, plus `LICENSED_APP_ID_*` and `LICENSED_V3_FEATURES_*` bitmasks for gated firmware features such as PTP, Onload, timestamps, sniffing, PIO, cut-through, and timer support.
- Queue lifecycle commands:
  - `MC_CMD_INIT_EVQ` / V2 / V3 configure event queues, DMA backing pages, timers, interrupt targets, event merging, low-latency/throughput/autoselected flag modes, and per-queue RX/TX merge timeouts.
  - `MC_CMD_INIT_RXQ` legacy through V5 define receive queue setup, DMA modes, packed stream/equal-stride super-buffer parameters, snapshot mode, event suppression, QDMA buffer size, and RX prefix selection.
  - `MC_CMD_INIT_TXQ` legacy/extended define transmit queue setup, checksum offload controls, timestamping, pacing bypass, TSOv2, CTPIO, descriptor proxying, absolute target EVQ, and QBB flow-control flags.
  - `MC_CMD_FINI_EVQ/RXQ/TXQ` tear down queues by instance.
- Filtering/parser commands:
  - `MC_CMD_FILTER_OP` base, EXT, and V3 define filter insert/remove/subscribe/replace operations, match fields, RX destination/mode/context, TX destination, MAC/VLAN/IP/port criteria, VXLAN/NVGRE/Geneve VNI/VSID handling, inner-frame match fields, and EF100/DPDK match action flags/marks.
  - `MC_CMD_GET_PARSER_DISP_INFO` reports supported filter match combinations, restrictions, security-rule metadata, supported VNIC encapsulation matches, and supported encapsulation types.
- VI/SR-IOV/PIO/TLP commands:
  - `MC_CMD_ALLOC_VIS`, `FREE_VIS`, `GET_PORT_ASSIGNMENT`, `GET_SRIOV_CFG`.
  - `ALLOC_PIOBUF` / `FREE_PIOBUF` use `SRIOV_CTG_ONLOAD`.
  - `GET/SET_VI_TLP_PROCESSING` expose PCIe TLP steering/order bits including TPH tags, relaxed ordering, ID-based ordering, no-snoop, and sync-data relaxed ordering.
- Capability discovery:
  - `MC_CMD_GET_CAPABILITIES` and V2-V5 responses expose feature flags, datapath firmware IDs, RX/TX parser/dispatcher firmware versions, hardware/licensed capabilities, TSO, CTPIO, event cut-through, filter action support, equal-stride support, VI window mode, PIO buffer counts, descriptor cache sizes, VF/PF assignment arrays, and MAC stats count.

Dependencies and integration role: this header is an ABI contract between kernel driver code and NIC firmware. It likely feeds generic MCDI packing/unpacking helpers elsewhere, which depend on these `_OFST`, `_LEN`, `_LBN`, `_WIDTH`, `_LEN(num)`, and `_NUM(len)` macros staying byte-for-byte compatible with firmware. The visible privilege category macros (`SRIOV_CTG_GENERAL`, `ADMIN`, `ONLOAD`) classify which functions may issue commands.

Risks: most structures are versioned by appending fields, so callers must check response lengths before reading newer fields. Several fields are unions or aliases, such as EVQ target interrupt vs target EVQ, recovery map vs FPT, equal-stride packed-stream deprecated names, and match action flags overlapping deprecated match action encoding. Incorrect DMA address counts, queue instance ownership, or unsupported firmware variants can cause firmware command failure or subtle datapath breakage. Network-order fields are explicitly mixed with little-endian MCDI scalar fields, so packing code must not treat all fields uniformly.

Study notes: read this as data layout, not executable logic. Track command evolution by comparing legacy, EXT, and Vn variants; later variants generally preserve earlier offsets and append new fields. For driver work, capability bits should gate optional queue/filter features before selecting newer request formats. For ABI work, avoid renumbering or resizing constants; additions should normally append fields and introduce a new message variant.

### Chunk 4: `chunk-457a7fe7fe2a-00004-of-00006`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

Partial view of a generated/ABI-style protocol header for Solarflare/Xilinx `sfc` network driver MCDI commands. This chunk defines wire-layout constants for `MC_CMD_GET_CAPABILITIES` response versions `V5` through `V12`, plus the start of `MC_CMD_V2_EXTN`.

Purpose: provide byte offsets, field lengths, bit positions (`LBN`), and bit widths for parsing firmware capability responses. Driver code using these macros must treat the response as a packed firmware ABI, not as C structs.

Important symbols:
- `MC_CMD_GET_CAPABILITIES_V{5..12}_OUT_LEN`: response sizes grow from `V5`/`V6` through `V12`.
- `FLAGS1`, `FLAGS2`, `FLAGS3`: capability bitmaps for datapath, queue, filtering, timestamping, RSS, MAE, VDPA, CXL, encapsulated MCDI, NVRAM, and related features.
- Firmware identity fields: `RX_DPCPU_FW_ID`, `TX_DPCPU_FW_ID`, `RXPD_FW_VERSION`, `TXPD_FW_VERSION`, with enums for standard, low-latency, packed-stream, rules-engine, DPDK, BIST, and test firmware variants.
- Hardware/license fields: `HW_CAPABILITIES`, `LICENSE_CAPABILITIES`.
- PF/VF topology fields: `PFS_TO_PORTS_ASSIGNMENT`, `NUM_VFS_PER_PF`, with sentinel values `ACCESS_NOT_PERMITTED`, `PF_NOT_PRESENT`, `PF_NOT_ASSIGNED`, and `INCOMPATIBLE_ASSIGNMENT`.
- VI/PIO fields: `NUM_VIS_PER_PORT`, `VI_WINDOW_MODE`, `NUM_PIO_BUFFS`, `SIZE_PIO_BUFF`; `V12` adds `NUM_VIS_PER_PORT2` for ports 4-7.
- Queue/RSS capacity fields added in later versions: guaranteed RX buffer sizes, RSS indirection bounds, RSS context counts, queue-size bitmaps, indirect map count.
- `TEST_RESERVED` fields in `V8+` are explicitly opaque for production drivers.
- `MC_CMD_V2_EXTN` begins an extended-command encapsulation format with bitfields for extended command number, actual length, and message type.

Dependencies/integration role: this header is consumed by low-level MCDI request/response handling code. The macros encode firmware ABI offsets used with accessor helpers elsewhere in the driver. Feature negotiation likely depends on response length checks before reading fields marked “Not present on older firmware.”

Risks:
- ABI fragility: incorrect offsets, lengths, or bit positions would silently misparse firmware responses.
- Version drift: many versions duplicate fields with incremental additions; callers must use returned message length/version-aware parsing.
- Sentinel handling matters for PF/port/VF mappings; `INCOMPATIBLE_ASSIGNMENT` must be treated like unassigned by old drivers.
- `TEST_RESERVED` must remain opaque in production paths.
- Queue/RSS fields use constraints such as power-of-two table sizes and availability-vs-guarantee distinctions; treating “supported” as “always available” would be wrong.

Study notes:
- The chunk is mostly declarative protocol metadata, not executable logic.
- Later versions extend prior layouts by appending fields, preserving earlier offsets.
- `FLAGS2` contains datapath and firmware-service capabilities such as TSO variants, CTPIO, timestamping, sniffing, dynamic sensors, and queue init behavior.
- `FLAGS3` introduces newer platform/offload features: WOL, RSS table sizing, MAE, VDPA, encapsulated MCDI, external MAE, NVRAM abort, CXL config, and low-latency RX event suppression.
- When reading driver code using this header, look for response-length guards before access to `FLAGS2`, `FLAGS3`, RSS, queue-size, indirect-map, and port-extended fields.

### Chunk 5: `chunk-457a7fe7fe2a-00005-of-00006`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

**Purpose:** This chunk is an ABI/protocol definition header for Solarflare/Xilinx `sfc` MCDI firmware commands. It defines command IDs, privilege categories, request/response lengths, field byte offsets, field sizes, bit positions, enum values, and variable-length array sizing macros used to pack and parse management-controller messages.

**Important symbols/configuration:**
- Push I/O and virtualization: `MC_CMD_LINK_PIOBUF`, `MC_CMD_UNLINK_PIOBUF`, `MC_CMD_VSWITCH_*`, `MC_CMD_VPORT_*`, `MC_CMD_VADAPTOR_*`, `MC_CMD_EVB_PORT_ASSIGN`.
- RSS configuration: `MC_CMD_RSS_CONTEXT_ALLOC/FREE`, key/table get/set, and flags get/set. V2 allocation adds configurable indirection-table size.
- Diagnostics/debug: `MC_CMD_DUMP_DO`, `MC_CMD_DUMP_CONFIGURE_UNSOLICITED`, `MC_CMD_GET_WORKAROUNDS`, `MC_CMD_CHECK_SCHEDULER_CREDITS`, `MC_CMD_KR_TUNE`.
- Privilege/security controls: command-specific `MC_CMD_0x*_PRIVILEGE_CTG` mappings, `MC_CMD_PRIVILEGE_MASK`, `MC_CMD_LINK_STATE_MODE`.
- Device/client model: `CLIENT_HANDLE`, `PCIE_FUNCTION`, `MC_CMD_CLIENT_*`, `MC_CMD_GET_CLIENT_HANDLE`, `MC_CMD_SET_VI_USER`, client MAC address commands.
- Virtio support: feature discovery/test, queue init/fini, and doorbell offset queries via `MC_CMD_VIRTIO_*`.
- MAE support: field mask/value structures, mport/link endpoint selectors, capability queries, counter allocation/free/streaming, encapsulation-header allocation/update/free, MAC-address allocation/free, and action-set allocation.
- Variable-length ABI helpers use patterns like `*_LEN(num)`, `*_NUM(len)`, `*_MINNUM`, `*_MAXNUM`, and `*_MAXNUM_MCDI2`.

**Dependencies:** Visible definitions depend on protocol-wide categories and enums defined elsewhere, including `SRIOV_CTG_*`, `PCIE_INTERFACE`, `MAE_COUNTER_TYPE`, `MAE_COUNTER_ID`, `MAE_MPORT_END`, `RSS_MODE`, `DESC_ADDR_REGION`, and MCDI error/capability definitions such as `MC_CMD_ERR_ENOSPC`, `MC_CMD_ERR_EINVAL`, `MC_CMD_GET_CAPABILITIES*`.

**Integration role:** This is not executable logic; it is a generated-style wire-format contract between host driver code and NIC firmware. Driver code should use these macros to allocate message buffers, populate fields at exact offsets, test response lengths, decode bitfields, and gate commands by advertised firmware capability and privilege category.

**Risks:**
- ABI correctness is fragile: changing offsets, lengths, enum values, or bit positions would break firmware communication.
- Several commands have V1/V2/V3 layouts; callers must select layouts based on firmware support and response length.
- Variable-length commands must validate count/length formulas carefully, especially MCDI vs MCDI2 maximums.
- Endianness matters: many MAE packet fields are explicitly `*_BE`, MACs are network order, while most scalar control fields are byte-offset protocol integers.
- Reserved fields often must be zero; nonzero reserved bits may cause firmware rejection.
- Some commands can reset functions, tear down queues, enter offline BIST, or perform insecure/debug operations, so privilege checks and capability checks are operationally important.

**Study notes:**
- Treat this file as the authoritative binary schema for MCDI messages in this driver subset.
- Prefer existing accessor/packing helpers elsewhere in the driver over manual pointer arithmetic when using these macros.
- The chunk begins and ends mid-file; the final visible line is an incomplete `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN_DO_SET_SRC_MPORT_LBN` definition, so later V2 action-set fields are unavailable here.
- The MAE structures are especially important for hardware offload: they encode match keys, masks, encapsulation fields, counters, action sets, and m-port selection in fixed byte layouts.

### Chunk 6: `chunk-457a7fe7fe2a-00006-of-00006`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

Partial header view defining MCDI protocol constants for Solarflare/Xilinx `sfc` firmware commands. This chunk is ABI-facing: it describes exact command IDs, request/response lengths, field offsets, field widths, enum values, and array sizing macros consumed by driver code that packs and unpacks management-controller messages.

Important areas visible:

- MAE action-set allocation variants:
  - `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN_*`
  - `MC_CMD_MAE_ACTION_SET_ALLOC_V3_IN_*`
  - V3 extends V2 with `RDP_OVERWRITE` and `NET_CHAN`.
  - Fields cover VLAN push/pop, encapsulation, delivery m-port, counter list/counter ID, MAC replacement IDs, source m-port reporting, DSCP/ECN modification, RDP route overwrite, and network channel override.
- Action-set lifecycle:
  - `MC_CMD_MAE_ACTION_SET_FREE`
  - `MC_CMD_MAE_ACTION_SET_LIST_ALLOC`
  - `MC_CMD_MAE_ACTION_SET_LIST_FREE`
  - Supports batching up to 32 frees, and action-set lists with up to 62 IDs for MCDI1 or 254 for MCDI2.
- MAE outer/action rules:
  - `MC_CMD_MAE_OUTER_RULE_INSERT/REMOVE`
  - `MC_CMD_MAE_ACTION_RULE_INSERT/UPDATE/DELETE`
  - `MAE_ACTION_RULE_RESPONSE` encodes either `ASL_ID` or `AS_ID`, lookup-control bits, CT/recirc options, and counter ID.
- M-port management:
  - `MC_CMD_MAE_MPORT_LOOKUP`
  - `MC_CMD_MAE_MPORT_ALLOC`
  - `MC_CMD_MAE_MPORT_FREE`
  - `MAE_MPORT_DESC`
  - `MC_CMD_MAE_MPORT_READ_JOURNAL`
  - Defines alias/VNIC/net-port types, UUID fields, caller capability flags, zombie state, function/VF metadata, and clear-on-read journal format.
- Generic table API:
  - `TABLE_FIELD_DESCR`
  - `MC_CMD_TABLE_LIST`
  - `MC_CMD_TABLE_DESCRIPTOR`
  - `MC_CMD_TABLE_INSERT`
  - `MC_CMD_TABLE_DELETE`
  - Describes dynamic table discovery, key/response field descriptors, table types such as direct/BCAM/TCAM/STCAM, mask behavior, priority, mask IDs, and packed 32-bit data layout.
- Low-latency queue support:
  - `MC_CMD_QUEUE_HANDLE`
  - `MC_CMD_ALLOC_LL_QUEUES`
  - `MC_CMD_FREE_LL_QUEUES`
  - Queue handles combine a 24-bit queue number with an 8-bit queue type.

Dependencies and integration role:

- The constants depend on shared MCDI concepts defined elsewhere in the same protocol header or related headers, including `SRIOV_CTG_MAE`, `SRIOV_CTG_GENERAL`, `MAE_COUNTER_ID`, `MAE_MCDI_ENCAP_TYPE`, `MAE_CT_VNI_MODE`, `TABLE_ID`, and null ID values referenced in comments.
- Driver code using this header must use these offsets and lengths exactly when constructing firmware command buffers.
- The visible commands are management-plane ABI definitions, not executable logic. Correctness depends on callers obeying reserved-field, capability, mutually-exclusive-field, and length constraints documented in comments.

Risks and sharp edges:

- Many fields overlap by design, such as `MASK_WIDTH`/`MASK_ID` and `RESP_WIDTH`/`PRIORITY`; callers must select interpretation based on table type and descriptor flags.
- Reserved fields often must be zero, or sometimes zero/`0xffffffff`; failing that can cause firmware rejection or undefined behavior.
- `COUNTER_LIST_ID` and `COUNTER_ID` are explicitly mutually exclusive for action-set allocation.
- `AS_ID` and `ASL_ID` are distinguishable by MSB convention, but both use `0xffffffff` as a null value in their own contexts.
- Variable-length macros encode ABI limits separately for MCDI1 and MCDI2; using the wrong max can overflow command buffers or truncate requests.
- Journal entries may grow: readers must honor `SIZEOF_MPORT_DESC` stride instead of assuming `MAE_MPORT_DESC_LEN`.

Study notes:

- Treat this file as firmware ABI, not normal internal C API. Field names ending in `_OFST`, `_LEN`, `_LBN`, and `_WIDTH` are packing contracts.
- The MAE model visible here is: allocate action sets, optionally group them into action-set lists, insert match/action rules that reference those IDs, and manage supporting objects such as counters, m-ports, outer rules, and tables.
- For table programming, first discover tables with `MC_CMD_TABLE_LIST`, inspect layout with `MC_CMD_TABLE_DESCRIPTOR`, then pack key/mask/response words according to `TABLE_FIELD_DESCR`.
- For low-latency queues, queue type lives in the high 8 bits of the handle and must be masked off before BAR indexing, per the comment.
