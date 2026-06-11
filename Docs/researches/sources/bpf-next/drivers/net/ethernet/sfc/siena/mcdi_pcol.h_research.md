# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h/chunk-7ab2114da331-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h/chunk-7ab2114da331-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h/chunk-7ab2114da331-00003-of-00004_research.md` |
| 4 | 786432-855174 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h/chunk-7ab2114da331-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7ab2114da331-00001-of-00004`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`

This chunk is a generated-looking protocol definition header for Solarflare/Xilinx Siena-family NIC management-controller communication, defining MCDI packet layout, command IDs, request/response ABI offsets, bit positions, lengths, enum values, and privilege categories. It is not implementation logic; it is the binary contract used by driver code to construct and parse firmware commands and events.

Important protocol symbols include `MCDI_PCOL_VERSION 2`, `MCDI_HEADER_*` bitfields, `MCDI_CTL_SDU_LEN_MAX_*`, shared-memory offsets like `MC_SMEM_P0_PDU_OFST`, boot-state flags like `MC_FW_STATE_BOOTING`, and event layouts such as `MCDI_EVENT_*`, `FCDI_EVENT_*`, and `MUM_EVENT_*`. Command definitions visible here cover low-level memory/register access (`MC_CMD_READ32`, `WRITE32`, `CSR_*`, `DBI_*`), boot and assertion handling (`COPYCODE`, `GET_BOOT_STATUS`, `GET_ASSERTS`, `REBOOT`), driver attach/link/MAC/PHY configuration, PTP timestamping, statistics, BIST, SR-IOV, memcpy/DMA helpers, WoL filters, and NVRAM update/read/write/verification flows.

Dependencies are mostly symbolic: many fields reference other macros defined in this file or later chunks, such as `SRIOV_CTG_*`, `MC_CMD_GET_CAPABILITIES_*`, and later command definitions. The header assumes driver-side helpers know how to apply `_OFST`, `_LEN`, `_LBN`, `_WIDTH`, `_NUM`, `_LEN(num)`, and `_NUM(len)` macros to byte buffers and bitfields. It also encodes hardware/firmware expectations such as endian-sensitive event recognition, DMA buffer sizing, page-aligned DMA addresses, and MCDI v1/v2 payload-size limits.

Its integration role is central ABI glue between the Siena Ethernet driver and NIC firmware/management controller. Driver code should use these constants to allocate exact request/response buffers, populate offsets, interpret event queues, validate returned lengths, negotiate capabilities/version responses, and enforce privileged command use. Several comments explicitly guide driver behavior, for example waiting for async RX flush events, using generation counters for MAC stats consistency, handling `MC_CMD_ERR_PROXY_PENDING`, checking optional response length before consuming extended assertion or BIST payloads, and pairing NVRAM update start/finish V2 operations.

Risks are ABI drift and unsafe buffer handling. Many responses are variable-length and have separate MCDI v1/v2 maximums; misuse of `LEN(num)` or `*_NUM(len)` could underflow, overflow, or parse absent data. Several aliases reuse command IDs or bit positions, notably `MC_CMD_PORT_RESET`/`MC_CMD_ENTITY_RESET` both at `0x20`, `MC_CMD_PTP_OP_GET_TIME_FORMAT`/`GET_ATTRIBUTES` both `0x16`, and overlapping DRV_ATTACH flags at bit 5. Some commands are explicitly insecure/admin-level or touch firmware/NVRAM/PCIe/MDIO state, so callers must respect privilege and lock comments. The chunk ends mid-definition at `MC_CMD_REBOOT_MODE`, so later constants and closing guards are unavailable here.

Study notes: treat this file as a packed wire-format specification, not normal C API surface. Pay attention to the naming convention: command ID, privilege category, `*_IN` request layout, `*_OUT` response layout, then versioned or typed variants. For compiler or binary-tooling study, this is useful as a dense example of macro-defined schemas: byte offsets, bitfield locations, variable-length array formulas, protocol versioning, ABI compatibility aliases, and hardware command namespaces encoded entirely in preprocessor constants.

### Chunk 2: `chunk-7ab2114da331-00002-of-00004`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`

Partial protocol-definition header for Solarflare/SFC Siena MCDI firmware commands. This chunk is macro-only ABI surface: command IDs, request/response lengths, field offsets, bit positions, enum values, variable-length array sizing macros, and SR-IOV privilege categories. It starts mid-`MC_CMD_REBOOT_MODE` and ends mid-`MC_CMD_GET_CAPABILITIES_V2`.

Important command groups visible:

- Sensor APIs: `MC_CMD_SENSOR_INFO`, `MC_CMD_READ_SENSORS`, `MC_CMD_SENSOR_SET_LIMS`, plus newer dynamic sensor commands `MC_CMD_DYNAMIC_SENSORS_LIST`, `GET_DESCRIPTIONS`, and `GET_READINGS`. These define fixed legacy sensor IDs, paged sensor masks, engineering flags, DMA/response modes, state enums, and dynamic handle-based sensor records.
- PHY/media/NVRAM/admin: `GET_PHY_STATE`, `GET_PHY_MEDIA_INFO`, `NVRAM_TEST`, `NVRAM_PARTITIONS`, `NVRAM_METADATA`, `GET_MAC_ADDRESSES`, `CLP`, and many NVRAM partition type IDs.
- MUM/QSFP support: `MC_CMD_MUM` multiplexes operations for versioning, raw I2C, register read/write, GPIO, sensors, clocks, FPGA load, QSFP operations, and DDR info. The request layouts heavily reuse header/opcode fields.
- Queue and datapath setup: `INIT_EVQ`, `INIT_RXQ` through V5, `INIT_TXQ`, corresponding `FINI_*`, VI allocation/query/dump, buffer table and PIO buffer allocation. These are DMA and ABI critical: queue init messages carry 4K-aligned host page addresses, queue indices, timer modes, packet prefix IDs, packed stream/equal-stride modes, QDMA buffer sizes, and checksum/timestamp/CTPIO flags.
- Filtering/parser dispatch: `MC_CMD_FILTER_OP` base, extended, and V3 layouts define match fields for L2/L3/L4, VLAN, unknown unicast/multicast, encapsulated VXLAN/Geneve/NVGRE inner-frame matches, RSS/.1p delivery, and DPDK-specific mark/flag actions. `GET_PARSER_DISP_INFO` reports supported match sets and restrictions.
- Capability and licensing structs: `GET_CAPABILITIES` and partially visible `GET_CAPABILITIES_V2` expose feature bits, RX/TX datapath firmware IDs, parser firmware versions, hardware/license capability words. `LICENSED_*` structs define application and firmware feature bitmasks.

Dependencies are mostly symbolic constants referenced from elsewhere in the same protocol family: `SRIOV_CTG_GENERAL`, `SRIOV_CTG_ADMIN`, `SRIOV_CTG_LINK`, `SRIOV_CTG_ONLOAD`, `SRIOV_CTG_INSECURE`, and command references such as `MC_CMD_NVRAM_TYPES`, `MC_CMD_GET_WORKAROUND`, `MC_CMD_RSS_CONTEXT_ALLOC`, `MC_CMD_DOT1P_MAPPING_ALLOC`, and `MC_CMD_GET_RX_PREFIX_ID`. Consumers are expected to pack/unpack byte buffers using these offsets and lengths rather than C structs.

Integration role: this file is the firmware/driver contract. Driver code should use these macros when constructing MCDI requests, validating response lengths, interpreting bitfields, and selecting command variants based on capabilities or firmware support. The many `_LEN(num)` and `_NUM(len)` helpers are central for variable-length MCDI and MCDI2 messages.

Risks and sharp edges:

- Offsets, widths, and lengths are ABI, not implementation details. Any mismatch corrupts firmware commands.
- Several commands have legacy and extended variants with overlapping fields but different total sizes.
- Variable-length arrays have different maxima for MCDI vs MCDI2.
- Some fields are unions or aliases, such as EVQ target vs IRQ number, VNI vs VSID, and CLP MAC variants.
- DMA addresses often require 4K alignment; `READ_SENSORS` can DMA or return inline for the special all-ones address.
- Feature use must be capability-gated: packed stream, equal-stride buffers, DPDK filter actions, dynamic sensors, QDMA buffer sizing, and RX prefix IDs are not universally valid.
- Some operations are disruptive or privileged: `TESTASSERT`, `WORKAROUND`, `SENSOR_SET_LIMS`, `READ_REGS`, MUM operations, SR-IOV configuration, and buffer-table/PIO management.
- Teardown ordering matters: `FINI_EVQ` fails with `EBUSY` if dependent RXQ/TXQ/EVQ users remain.
- The chunk boundary truncates the final `MC_CMD_GET_CAPABILITIES_V2_OUT_RXPD_FW_TYPE_SIENA_COMPAT_PM` define, so the visible text alone should not be treated as a complete header excerpt.

Study notes: read this as a generated protocol map. Track command ID, privilege category, request length, response length, and field byte offset before studying caller code. For queue/filter paths, compare the selected command variant against advertised capabilities. For sensors, distinguish legacy numbered/page-based sensors from dynamic handle-based sensors.

### Chunk 3: `chunk-7ab2114da331-00003-of-00004`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`

This chunk is a generated-looking MCDI protocol header for the Solarflare/Xilinx `sfc/siena` Ethernet driver. It defines wire-format constants for management-controller commands: command IDs, request/response lengths, field byte offsets, field lengths, bit positions, bit widths, enum values, and privilege categories.

Important visible areas:

- `MC_CMD_GET_CAPABILITIES_V2_OUT` through `MC_CMD_GET_CAPABILITIES_V9_OUT` describe progressively larger capability response layouts.
- Capability fields include:
  - `FLAGS1`, `FLAGS2`, and later `FLAGS3` bitfields.
  - RX/TX DPCPU firmware IDs.
  - RXPD/TXPD firmware version fields split into `REV` and `TYPE`.
  - hardware and license capability words.
  - PF-to-port assignment arrays and VF counts.
  - VI, descriptor-cache, PIO, CTPIO, VFIFO stuffing, MAC stats, filter mark, RX buffer size, RSS, WOL, MAE, VDPA, and test-reserved capability data.
- `MC_CMD_V2_EXTN` defines an encapsulation format for v2 extended commands, including extended command number, actual command length, and message type.
- Command blocks define ABI layouts for operations such as:
  - `MC_CMD_LINK_PIOBUF` / `UNLINK_PIOBUF`
  - `MC_CMD_VSWITCH_ALLOC`, `FREE`, `QUERY`
  - `MC_CMD_VPORT_ALLOC`, `FREE`
  - `MC_CMD_VADAPTOR_ALLOC`, `FREE`, `SET_MAC`, `GET_MAC`, `QUERY`
  - `MC_CMD_EVB_PORT_ASSIGN`
  - `MC_CMD_RDWR_A64_REGIONS`
  - `MC_CMD_ONLOAD_STACK_ALLOC`, `FREE`
  - `MC_CMD_RSS_CONTEXT_ALLOC`, `FREE`, `SET_KEY`, `GET_KEY`, `SET_TABLE`, `GET_TABLE`, `WRITE_TABLE`, `READ_TABLE`, `SET_FLAGS`, partial `GET_FLAGS`

Dependencies are macro-level rather than C type dependencies. Visible external symbols include privilege categories such as `SRIOV_CTG_ONLOAD`, `SRIOV_CTG_GENERAL`, and `SRIOV_CTG_ADMIN`, which must be defined elsewhere. Consumers also need accessor helpers capable of interpreting byte offsets, bit positions, little-endian fields, arrays, and variable-length MCDI payloads.

Integration role: this file is an ABI contract between the kernel driver and NIC management firmware. Driver code should use these constants to pack commands and unpack responses exactly. The repeated versioned capability layouts allow the driver to check response length before reading fields added by newer firmware.

Main risks:

- Many fields are only present on newer firmware; comments repeatedly require length checks before access.
- Several enum values intentionally alias each other, such as `FULL_FEATURED`/`VSWITCH` and `FIRST_PKT`/`TESTFW_TELEMETRY`; code must not assume enum names are unique values.
- Bit aliases exist, for example `INIT_EVQ_TYPE_SUPPORTED` and `INIT_EVQ_V2`, and `EQUAL_STRIDE_SUPER_BUFFER` / `EQUAL_STRIDE_PACKED_STREAM`.
- ABI offsets are fixed; changing these macros or using wrong response-version constants would corrupt command parsing.
- RSS handling has compatibility traps: selectable table-size support changes which commands should be used, and newer RSS mode fields must only be set when `ADDITIONAL_RSS_MODES` is reported.
- Some fields are explicitly opaque or test-only, such as `TEST_RESERVED`; production driver logic should not interpret them.

Study notes: read this as protocol data, not business logic. The pattern is command ID, privilege category, input layout, output layout, then nested field constants. For capability responses, compare versions by appended fields: V3 adds VI window and VFIFO stuffing data; V4 adds MAC stats count; V5 adds filter mark maximum; V6 adds guaranteed RX buffer sizes; V7 adds `FLAGS3`; V8 adds opaque test-reserved data; V9 adds detailed RSS sizing and pool limits.

### Chunk 4: `chunk-7ab2114da331-00004-of-00004`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`

Partial view of a generated/protocol header defining MCDI command IDs, privilege categories, request/response wire layouts, field offsets, lengths, bit positions, and enum values for Solarflare/Xilinx `sfc/siena` NIC firmware interactions.

Purpose: this chunk is ABI-facing firmware protocol definition. It does not implement behavior; it gives C preprocessor constants used by driver code to build and parse MCDI messages exactly.

Important symbols and configuration:
- RSS context GET flags fields define legacy `_EN` bits and newer per-traffic-class RSS mode nibbles for TCP/UDP/other IPv4/IPv6.
- V-port management: `MC_CMD_VPORT_ADD_MAC_ADDRESS`, `DEL_MAC_ADDRESS`, `GET_MAC_ADDRESSES`, `VPORT_RECONFIGURE`, and `EVB_PORT_QUERY`.
- Device/system operations: `MC_CMD_GET_CLOCK`, `TRIGGER_INTERRUPT`, `SHMBOOT_OP`, `SET_PSU`, `GET_FUNCTION_INFO`, `ENABLE_OFFLINE_BIST`, `READ_FUSES`, `FUSE_DIAGS`.
- Licensing: legacy `MC_CMD_LICENSING`, V3 licensing commands, app/feature state queries, validation, masking, and temporary license installation/status.
- Parser/dispatcher and encapsulation: `SET/GET_PARSER_DISP_CONFIG`, `SET_TUNNEL_ENCAP_UDP_PORTS`, `VNIC_ENCAP_RULE_ADD/REMOVE`.
- Port and privilege control: `GET_PORT_MODES`, `OVERRIDE_PORT_MODE`, `GET_WORKAROUNDS`, `PRIVILEGE_MASK`, `PRIVILEGE_MODIFY`, `LINK_STATE_MODE`.
- Shared structure definitions: `TUNNEL_ENCAP_UDP_PORT_ENTRY`, `FUNCTION_PERSONALITY`, and `PCIE_FUNCTION`.

Dependencies and integration role:
- Depends on previously defined privilege category macros such as `SRIOV_CTG_GENERAL`, `SRIOV_CTG_ADMIN`, and `SRIOV_CTG_INSECURE`.
- Many comments reference other protocol definitions not visible in this chunk, such as `MC_CMD_VPORT_ALLOC`, `MC_CMD_WORKAROUND`, `TLV_PORT_MODE_*`, `LICENSED_*`, `MAE_MPORT_SELECTOR_ASSIGNED`, and `MAE_MCDI_ENCAP_TYPE`.
- Driver code using this header must use these constants for byte offsets, little wire-field widths, variable-length message sizing macros, and MCDI/MCDI2 maximum payload differences.

Risks:
- ABI fragility is high: changing any numeric command ID, offset, length, bit number, or enum value would break firmware-driver compatibility.
- Several commands are privileged or dangerous: PSU adjustment is explicitly warranty-voiding; offline BIST tears down queues and requires reboot; tunnel UDP port updates may reset all functions; insecure commands are restricted on secure adapters.
- Variable-length response macros require careful bounds handling, especially where MCDI and MCDI2 max sizes differ.
- Some comments document compatibility traps, notably RSS legacy `_EN` vs `_MODE` behavior and workaround reporting for older firmware.

Study notes:
- Treat this file as generated protocol source, not normal hand-written logic.
- The naming convention is systematic: `MC_CMD_<CMD>_{IN,OUT}_<FIELD>_{OFST,LEN,LBN,WIDTH}`.
- `_OFST` is byte offset, `_LEN` is byte length, `_LBN` is bit position, `_WIDTH` is bit width.
- `_LEN(num)` and `_<ARRAY>_NUM(len)` macros describe variable-size payload packing.
- Privilege category macros after each command are part of the command authorization model and are as important as the layout constants.
