# Chunk Research: chunk_62473ec21e59_0002

Source path: `sources/linux/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`
Line range: 5898-11303

## Scope

This chunk is a generated MCDI protocol-definition slice for the Solarflare/SFC Siena driver. It contains preprocessor constants for command IDs, privilege categories, request and response lengths, field offsets, bit positions, bit widths, enum values, and a set of packed structure layouts used by host driver code when constructing and decoding MCDI messages.

The range begins inside the tail of `MC_CMD_REBOOT_MODE`, exposing only the Snapper reboot-mode enum values, the `FAKE` bitfield, and `MC_CMD_REBOOT_MODE_OUT`. It then covers complete definitions for sensor, PHY, wake-on-LAN offload, NVRAM, CLP, MUM, dynamic sensor, event-control, queue, filter, VI, SR-IOV, PIO buffer, and base capability commands. The range ends inside `MC_CMD_GET_CAPABILITIES_V2_OUT`, so later V2 fields and later capability response revisions are outside this chunk.

There are no C functions, structs, or executable statements. The API surface is entirely macro data consumed by MCDI request builders, response decoders, and compile-time layout checks.

## APIs And Data Defined

- `MC_CMD_SENSOR_INFO` and `MC_CMD_READ_SENSORS` define fixed and extended sensor discovery/read protocols. Sensor info uses page-aware masks, `MC_CMD_SENSOR_INFO_ENTRY_TYPEDEF` threshold ranges, and a large sensor-type enum. Readings use DMA or an all-ones DMA address sentinel for in-response values, plus `MC_CMD_SENSOR_VALUE_ENTRY_TYPEDEF` with 16-bit value, 8-bit state, and 8-bit type.
- `MC_CMD_GET_PHY_STATE`, `MC_CMD_SETUP_8021QBB`, `MC_CMD_WOL_FILTER_GET`, `MC_CMD_ADD_LIGHTSOUT_OFFLOAD`, `MC_CMD_REMOVE_LIGHTSOUT_OFFLOAD`, and `MC_CMD_MAC_RESET_RESTORE` define link/PHY, priority-flow-control, wake filter, lights-out ARP/NS offload, and MAC reset/restore layouts.
- `MC_CMD_TESTASSERT` and `MC_CMD_WORKAROUND` expose administrative/test controls, including a V2 assert input carrying a thread index, saved program counter, and thread address, and workaround selector values such as Bug17230, Bug35388, Bug41750, Bug61265, and Bug61297 variants.
- `MC_CMD_GET_PHY_MEDIA_INFO`, `MC_CMD_NVRAM_TEST`, `MC_CMD_NVRAM_PARTITIONS`, and `MC_CMD_NVRAM_METADATA` define media EEPROM/page retrieval, NVRAM test status, partition bitmasks, and metadata fields including subtype, version words, build time, flags, description, and optional extra partition fields.
- `MC_CMD_MRSFP_TWEAK`, `MC_CMD_SENSOR_SET_LIMS`, `MC_CMD_GET_RESOURCE_LIMITS`, and `MC_CMD_GET_MAC_ADDRESSES` expose transceiver tuning, runtime sensor limit updates, EVQ/RXQ/TXQ resource limits, and base/count MAC address discovery.
- `MC_CMD_CLP` is a multiplexed command for CLP operations. Visible subcommands include default, set/get MAC, V2 set/get MAC with PCI function fields, and set/get boot flags.
- `MC_CMD_MUM` is a multiplexed MUM operation command. The chunk defines operations for null, version, raw I2C, read/write, logging, GPIO, sensor reads, clock programming, FPGA load, ATB sensor reads, QSFP operations, and DDR info, plus matching responses for variable-length reads and media data.
- `MC_CMD_DYNAMIC_SENSORS_LIST`, `MC_CMD_DYNAMIC_SENSORS_GET_DESCRIPTIONS`, and `MC_CMD_DYNAMIC_SENSORS_GET_READINGS` define the newer handle/generation based sensor API, with 64-byte sensor descriptions, 12-byte readings, generation counts, and variable arrays bounded differently for MCDI1 and MCDI2.
- `MC_CMD_EVENT_CTRL` defines a Riverhead event category subscription message for link-change, sensor, RX error, TX error, firmware alert, and MC reboot event classes.
- Shared structure layouts in this range include `EVB_PORT_ID`, `EVB_VLAN_TAG`, `BUFTBL_ENTRY`, `NVRAM_PARTITION_TYPE`, `LICENSED_APP_ID`, `LICENSED_FEATURES`, `LICENSED_V3_APPS`, `LICENSED_V3_FEATURES`, `TX_TIMESTAMP_EVENT`, `RSS_MODE`, `CTPIO_STATS_MAP`, and `QUEUE_CRC_MODE`.
- `MC_CMD_READ_REGS` exposes an insecure register read command returning a variable array of 32-bit values.
- Queue lifecycle commands define the event, RX, and TX queue protocol: `MC_CMD_INIT_EVQ`, `MC_CMD_INIT_RXQ`, `MC_CMD_INIT_TXQ`, `MC_CMD_FINI_EVQ`, `MC_CMD_FINI_RXQ`, and `MC_CMD_FINI_TXQ`. EVQ has legacy and V2 inputs, interrupt/timer/count modes, and DMA backing-page arrays. RXQ has legacy, extended, V3, V4, and V5 inputs adding packed-stream/equal-stride modes, snapshot length, buffer size, and RX prefix ID. TXQ has legacy and extended inputs with checksum, timestamp, TSOv2, CTPIO, M2M, descriptor proxy, and QBB flags.
- Buffer-table and PIO commands define Onload-facing resources: `MC_CMD_ALLOC_BUFTBL_CHUNK`, `MC_CMD_PROGRAM_BUFTBL_ENTRIES`, `MC_CMD_FREE_BUFTBL_CHUNK`, `MC_CMD_ALLOC_PIOBUF`, and `MC_CMD_FREE_PIOBUF`.
- `MC_CMD_FILTER_OP` defines base, extended, and V3 filter requests plus base and extended responses. It covers insert/remove/subscribe/unsubscribe/replace operations, match-field bitmasks, RX destinations and modes, TX destination flags, IPv4/IPv6-style address fields, VXLAN/Geneve/NVGRE VNI/VSID matching, inner-frame fields, DPDK match actions, and opaque filter handles.
- `MC_CMD_GET_PARSER_DISP_INFO` defines parser-dispatcher introspection operations for supported filter matches, insertion restrictions, security-rule information, encapsulated RX matches, and VNIC encapsulation matches.
- Port, VI, SR-IOV, and debug commands include `MC_CMD_GET_PORT_ASSIGNMENT`, `MC_CMD_SET_PORT_ASSIGNMENT`, `MC_CMD_ALLOC_VIS`, `MC_CMD_FREE_VIS`, `MC_CMD_GET_SRIOV_CFG`, `MC_CMD_SET_SRIOV_CFG`, `MC_CMD_GET_VI_ALLOC_INFO`, and `MC_CMD_DUMP_VI_STATE`.
- `MC_CMD_GET_CAPABILITIES` and the visible start of `MC_CMD_GET_CAPABILITIES_V2` define base capability flags, RX/TX datapath CPU firmware IDs, RX/TX protocol-driver firmware version fields, hardware capability bits, and licensed capability bits.

## Control Flow

This chunk has no direct runtime control flow. It influences control flow through macro-expanded message construction and validation in driver code.

Typical consuming flow:

1. Driver code allocates an MCDI input/output buffer with `MCDI_DECLARE_BUF()` using a `*_LEN`, `*_LENMIN`, or `*_LENMAX` macro from this header.
2. The caller writes fields using offsets and lengths such as `MC_CMD_READ_SENSORS_EXT_IN_DMA_ADDR_OFST` or bit definitions such as `MC_CMD_INIT_RXQ_V5_IN_DMA_MODE_LBN`.
3. The caller invokes `efx_siena_mcdi_rpc()` with a command ID such as `MC_CMD_SENSOR_INFO` or `MC_CMD_GET_PHY_STATE`.
4. Response length is checked against the visible `*_OUT_LEN` or `*_OUT_LENMIN` constants.
5. Response fields, arrays, flags, and enums are decoded using the same macro namespace.

Visible local consumers confirm this pattern for the Siena tree: `mcdi_mon.c` uses `MC_CMD_SENSOR_INFO` and `MC_CMD_READ_SENSORS` to populate monitor data, and `mcdi_port_common.c` uses `MC_CMD_GET_PHY_STATE` for link/PHY state. Many other definitions in this chunk are protocol-wide constants carried in the generated header even if not directly used by the Siena subset.

Several commands encode their own sub-dispatch flow in data fields rather than C code. `MC_CMD_CLP`, `MC_CMD_MUM`, `MC_CMD_FILTER_OP`, and `MC_CMD_GET_PARSER_DISP_INFO` all select operation-specific layouts by an `OP`, opcode, or command-header field, with the corresponding request/response variants laid out in adjacent macros.

## State And Data Effects

- The header itself has no mutable state. It defines the ABI used to exchange state with management-controller firmware.
- Sensor commands expose platform sensor tables, threshold windows, reading state, engineering sensor flags, event expectations, and the dynamic-sensor generation model.
- Queue commands affect hardware resources for event queues, RX DMA queues, TX DMA queues, interrupt vectors, timer behavior, descriptor backing memory, packet prefix formats, equal-stride super-buffer mode, checksum offload, timestamping, CTPIO, and QBB priority behavior.
- Filter commands affect parser-dispatcher state, receive delivery, RSS or dot1p contexts, multicast/unicast default handling, encapsulated traffic matching, and DPDK-specific match actions.
- NVRAM, MUM, CLP, workaround, and test commands can reach persistent configuration, board support microcontrollers, GPIOs, QSFP/media metadata, clock programming, firmware test hooks, and firmware workaround toggles.
- Capability commands provide feature-gating state used by consumers before enabling newer queue modes, filters, datapath firmware behavior, or SR-IOV/VI arrangements.

## Dependencies

- This chunk depends on the broader generated MCDI ABI conventions in `mcdi_pcol.h`: field names use `*_OFST`, `*_LEN`, `*_LBN`, `*_WIDTH`, `*_NUM`, `*_MINNUM`, and `*_MAXNUM` suffixes, and command IDs are shared across driver and firmware.
- The privilege category macros reference categories such as `SRIOV_CTG_GENERAL`, `SRIOV_CTG_LINK`, `SRIOV_CTG_ADMIN`, `SRIOV_CTG_INSECURE`, and `SRIOV_CTG_ONLOAD`, whose meanings and enforcement are outside this slice.
- Local Siena code uses these macros through MCDI helper APIs declared elsewhere, including buffer declaration/access macros and `efx_siena_mcdi_rpc()`.
- `mcdi_mon.c` depends directly on the sensor definitions in this chunk. It also relies on the page-mask and dynamic length formulas when validating `MC_CMD_SENSOR_INFO` responses.
- `mcdi_port_common.c` depends directly on `MC_CMD_GET_PHY_STATE` constants for PHY-state RPC and response decoding.
- `mcdi.h` contains capability field helper macros targeting later capability response variants; this chunk defines the base and V2 forms but not the V8 fields referenced by those helpers.
- Several documented references point to commands or events outside this chunk, such as `MC_CMD_GET_BOARD_CFG`, `MC_CMD_RSS_CONTEXT_ALLOC`, `MC_CMD_DOT1P_MAPPING_ALLOC`, `MC_CMD_VNIC_ENCAP_RULE_ADD`, `MC_CMD_GET_RX_PREFIX_ID`, `CODE_DYNAMIC_SENSORS_CHANGE`, and later `MC_CMD_GET_CAPABILITIES_V*` revisions.

## Risks And Invariants

- Numeric layout fidelity is the main invariant. Offsets, lengths, array bounds, bit positions, enum values, and command IDs are firmware ABI, so a change can compile cleanly while breaking MCDI message interpretation.
- Variable-length formulas must remain paired with their corresponding array offsets. Examples include sensor entries, MUM raw data, queue DMA address arrays, parser supported-match arrays, dynamic sensor handles/readings/descriptions, and MCDI2 maximum lengths.
- Boundary handling is important: the chunk starts mid-command and ends mid-response. Chunk-local validation must not assume a complete `MC_CMD_REBOOT_MODE` or complete `MC_CMD_GET_CAPABILITIES_V2` definition.
- Several fields intentionally alias the same byte offset or word. Examples include EVQ `TARGET_EVQ` and `IRQ_NUM`, RXQ V4/V5 `V4_DATA` and `BUFFER_SIZE_BYTES`, and VNI/VSID subfields inside the same 32-bit word. Duplicate-offset checks must account for documented unions and overlays.
- Endianness-sensitive network fields are specified as bytes in network order for filter MAC, VLAN, port, Ethernet type, and IP-address fields. Consumers must not treat all 16-bit and 32-bit fields in filter payloads as host-endian integers.
- DMA address fields are split into low/high 32-bit halves while also described as 64-bit addresses. Buffer alignment and sentinel values are part of the contract for sensors and queue setup.
- Feature gating is required. Queue modes, DPDK match actions, VXLAN/NVGRE matching, CTPIO, QBB, dynamic sensors, and capability response variants are only valid when firmware advertises support or when the appropriate firmware variant is running.
- Privilege category macros matter for SR-IOV and security. Commands marked admin, insecure, link, or Onload-facing should not be exposed as if they were general unprivileged operations.
- Generated synonym values are intentional in multiple places, such as deprecated packed-stream names and RX/TX PD firmware type aliases. Removing aliases can break older consumers even when the numeric value is unchanged.

## Unresolved Cross-Chunk References

- The complete `MC_CMD_REBOOT_MODE` input and command header are before line 5898.
- The remainder of `MC_CMD_GET_CAPABILITIES_V2_OUT` and later capability response versions are after line 11303. The visible capability data is therefore not the full capability ABI carried by this header.
- The event definitions referenced by sensor and event-control comments, especially sensor-state change and dynamic-sensor table-change events, are outside this chunk.
- MCDI helper macros and functions that actually pack/unpack these layouts are outside this chunk, so this report can identify the protocol contract but not every caller-side validation path.
- Firmware-side command implementations are not visible here; comments describe expected behavior, but response population, privilege enforcement, and hardware side effects live outside the driver source slice.
- Commands referenced by comments but not defined in this range, including RSS context allocation, dot1p mapping allocation, VNIC encapsulation rule insertion, RX prefix ID allocation, and board configuration, need other chunks for full dependency tracing.
