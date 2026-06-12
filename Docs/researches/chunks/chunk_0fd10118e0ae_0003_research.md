# Chunk Research: chunk_0fd10118e0ae_0003

Source: `sources/linux/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`  
Line range: 11304-15708

## Scope

This chunk is part of a generated Solarflare/SFC MCDI protocol header. It defines wire-format constants for capability response variants, v2 command encapsulation, virtual switch/port/adaptor management, Onload stack IDs, 64-bit region register assignment, and RSS context management. There is no executable C control flow in this chunk; behavior is expressed through command IDs, request/response lengths, field offsets, bit positions, enum values, and comments describing firmware-side semantics.

## APIs And Message Contracts

### `MC_CMD_GET_CAPABILITIES_V2_OUT` tail fields

The chunk begins mid-definition of `MC_CMD_GET_CAPABILITIES_V2_OUT`. It covers RX/TX packet datapath firmware type enums, hardware and license capability words, and `FLAGS2` capability bits. `FLAGS2` includes TSO v2/v3, encapsulated TSO, EVQ timer control, event/RX cut-through, TX VFIFO ultra-low-latency mode, MAC stats support, EVQ init variants, timestamping, RX/TX sniffing, NVRAM verify reporting, background MCDI, MCDI DB return, CTPIO, TSA support/binding, adapter authentication, filter action flag/mark, equal-stride super-buffer/packed-stream support, L3XUDP, no-TX-checksum subvariant, VI spreading, RXDP HLB idle, RXQ creation variants, bundle update, dynamic sensors, and NVRAM polling support.

The V2 tail also defines:

- `TX_TSO_V2_N_CONTEXTS` at offset 24.
- PF-to-port assignment array at offset 26, with special values `ACCESS_NOT_PERMITTED`, `PF_NOT_PRESENT`, `PF_NOT_ASSIGNED`, and `INCOMPATIBLE_ASSIGNMENT`.
- VFs-per-PF array at offset 42.
- VIs-per-port array at offset 58.
- RX/TX descriptor cache size exponents, PIO buffer count, and PIO buffer size.

### Capability response versions V3 through V9

`MC_CMD_GET_CAPABILITIES_V3_OUT` through `MC_CMD_GET_CAPABILITIES_V9_OUT` are successive response layouts with mostly repeated baseline fields and growing tails:

- V3 length 76: preserves the main `FLAGS1`/firmware ID/PD firmware version/`FLAGS2`/resource-count layout and includes VI window mode and VFIFO stuffing counts.
- V4 length 78: adds `MAC_STATS_NUM_STATS`, used to size MAC stats DMA buffers and avoid truncation.
- V5 length 84: adds `FILTER_ACTION_MARK_MAX`, valid when filter action mark capability is set.
- V6 length 148: adds `GUARANTEED_RX_BUFFER_SIZES`, an array of 16 32-bit sizes used when RX queues must be created with explicit buffer sizes.
- V7 length 152: adds `FLAGS3`, with bits for Wake-on-LAN Etherwake, RSS even spreading, RSS selectable table size, MAE support, vDPA support, per-encap-rule RX VLAN stripping, extended-width EVQs, and unsolicited event credit.
- V8 length 160: adds an opaque 8-byte `TEST_RESERVED` field for host-side test software; production drivers are told to treat it as opaque.
- V9 length 184: adds RSS sizing/resource limits: min/max indirection table size, max exclusive-mode indirection queues, max even-spreading queues, total RSS contexts, and shared RSS table pool size.

These layouts depend heavily on response-length checking. Several comments explicitly say fields are not present on older firmware and must be gated by length.

### `MC_CMD_V2_EXTN`

`MC_CMD_V2_EXTN` (`0x7f`) is a v2 extended command encapsulation. Its 4-byte input word carries:

- 15-bit extended command number.
- 10-bit actual encapsulated command length.
- 4-bit message type.

Message type enum values distinguish normal MC-directed MCDI messages from TSA-directed messages. The comment says TSA responses of this type are not defined.

### PIO buffer link management

`MC_CMD_LINK_PIOBUF` (`0x92`, `SRIOV_CTG_ONLOAD`) links an allocated push I/O buffer handle to a TX queue/VI instance. Request length is 8 bytes, response length is 0.

`MC_CMD_UNLINK_PIOBUF` (`0x93`, `SRIOV_CTG_ONLOAD`) unlinks by TXQ/VI instance. Request length is 4 bytes, response length is 0.

### Virtual switch, v-port, and v-adaptor management

This chunk defines a stateful EVB/vswitch object model:

- `MC_CMD_VSWITCH_ALLOC` (`0x94`) creates and initializes a v-switch for an upstream port. It takes a switch type (`VLAN`, `VEB`, obsolete `VEPA`, `MUX`, test type), flags including auto-port creation, and a VLAN-tag count constraint.
- `MC_CMD_VSWITCH_FREE` (`0x95`) frees the v-switch connected to an upstream port.
- `MC_CMD_VSWITCH_QUERY` (`0x63`) is currently an empty placeholder that can check whether a v-switch is connected to a given EVB port by success or `ENOENT`.
- `MC_CMD_VPORT_ALLOC` (`0x96`) allocates a v-port under a v-switch. It takes a v-port type, auto-port and VLAN-restrict flags, VLAN tag count, and up to two packed 16-bit VLAN tags. It returns a 32-bit v-port handle.
- `MC_CMD_VPORT_FREE` (`0x97`) frees a v-port handle.
- `MC_CMD_VADAPTOR_ALLOC` (`0x98`) allocates a v-adaptor connected to a port. It takes flags for auto-vadaptor and allowing MAC changes while filters are installed, RX VLAN stripping count, transparent VLAN tag insertion/removal count and tags, and a MAC address. `AUTO_MAC` is encoded as zero.
- `MC_CMD_VADAPTOR_FREE` (`0x99`) frees by upstream port.
- `MC_CMD_VADAPTOR_SET_MAC` (`0x5d`) and `MC_CMD_VADAPTOR_GET_MAC` (`0x5e`) mutate/read the v-adaptor MAC address.
- `MC_CMD_VADAPTOR_QUERY` (`0x61`) returns port flags, v-adaptor flags, and remaining VLAN tag capacity.
- `MC_CMD_EVB_PORT_ASSIGN` (`0x9a`) assigns an EVB port to a PCI function, encoding PF and VF as two 16-bit fields in one 32-bit word.

Most of these commands use `SRIOV_CTG_GENERAL`; the PIO commands use `SRIOV_CTG_ONLOAD`.

### 64-bit region assignment

`MC_CMD_RDWR_A64_REGIONS` (`0x9b`, `SRIOV_CTG_ADMIN`) reads or writes four 32-bit region values. The request has four region fields plus a one-byte write mask; bits set in the mask write the corresponding region, clear bits read. The response always returns all four region values regardless of write mask state.

### Onload stack IDs

`MC_CMD_ONLOAD_STACK_ALLOC` (`0x9c`, `SRIOV_CTG_ONLOAD`) allocates an Onload stack ID for an upstream port and returns a 32-bit handle. `MC_CMD_ONLOAD_STACK_FREE` (`0x9d`) frees such a handle.

### RSS context management

This chunk defines RSS context lifecycle and configuration commands:

- `MC_CMD_RSS_CONTEXT_ALLOC` (`0x9e`) allocates an RSS context for an upstream port. Context types are exclusive, shared, and even spreading. It takes a queue count and returns an opaque 32-bit RSS context ID; `0xffffffff` is guaranteed invalid.
- `MC_CMD_RSS_CONTEXT_ALLOC_V2_IN` extends allocation with `INDIRECTION_TABLE_SIZE`, which must be a power of two and is bounded by V9 capability fields. It can fail with `MC_CMD_ERR_ENOSPC` if the common table pool lacks space.
- `MC_CMD_RSS_CONTEXT_FREE` (`0x9f`) releases a context.
- `MC_CMD_RSS_CONTEXT_SET_KEY`/`GET_KEY` (`0xa0`/`0xa1`) set/read a 40-byte Toeplitz key. Comments flag unresolved endianness concerns.
- `MC_CMD_RSS_CONTEXT_SET_TABLE`/`GET_TABLE` (`0xa2`/`0xa3`) set/read a fixed 128-entry, one-byte-per-entry indirection table. Comments say these are only for the default 128-entry table case.
- `MC_CMD_RSS_CONTEXT_WRITE_TABLE`/`READ_TABLE` (`0x13e`/`0x13f`) operate on portions of selectable-size indirection tables. These must be used when the `RSS_SELECTABLE_TABLE_SIZE` capability bit is set. MCDI v1 and MCDI2 maximum payload sizes differ: writes allow 62 or 254 entries, reads allow 124 or 508 requested indices and 126 or 510 returned values.
- `MC_CMD_RSS_CONTEXT_SET_FLAGS` (`0xe1`) controls RSS hashing for IPv4/TCPv4/IPv6/TCPv6 legacy enable bits plus 4-bit RSS mode fields for TCP/UDP/other IPv4/IPv6.
- `MC_CMD_RSS_CONTEXT_GET_FLAGS` (`0xe2`) begins at the end of this chunk. Its output is 8 bytes, but the detailed returned fields continue after line 15708.

## Control Flow And State

The header does not contain branches or function bodies. The implied control flow is protocol sequencing:

- Capability discovery comes first. Drivers must inspect command support, response lengths, and capability bits before using later fields or newer command variants.
- Resource allocation commands return opaque handles that must be carried into later commands and eventually freed. This applies to v-port IDs, Onload stack IDs, and RSS context IDs.
- Virtual networking setup is hierarchical: upstream port or EVB port, then v-switch, then v-port, then v-adaptor and MAC/VLAN configuration.
- RSS configuration is staged: allocate context, optionally set key, configure table or partial table depending on capability, set flags/modes, then free.
- Selectable RSS table support changes the valid command path: `WRITE_TABLE`/`READ_TABLE` replace fixed `SET_TABLE`/`GET_TABLE` when the capability bit is set.

State is firmware-owned. Host-visible state consists of handles, capability bitmaps, layout lengths, queue/table sizing limits, and externally visible configuration such as VLAN tags, MAC address, assigned PF/VF, region values, and RSS key/table/flags.

## Dependencies

Visible dependencies in this chunk include:

- Privilege category macros: `SRIOV_CTG_ONLOAD`, `SRIOV_CTG_GENERAL`, and `SRIOV_CTG_ADMIN`.
- MCDI encoding conventions: `_OFST`, `_LEN`, `_LBN`, `_WIDTH`, `_NUM`, `_LENMIN`, `_LENMAX`, and MCDI2-specific maximums.
- Earlier capability definitions and command layouts outside this range, especially the start of `MC_CMD_GET_CAPABILITIES` and `MC_CMD_GET_CAPABILITIES_V2_OUT`.
- Later definitions after line 15708 for the remainder of `MC_CMD_RSS_CONTEXT_GET_FLAGS_OUT`.
- External command references: `MC_CMD_FILTER_OP_V3/MATCH_MARK_VALUE`, `MC_CMD_GET_CAPABILITIES_V9`, `MC_CMD_ERR_ENOSPC`, `INIT_RXQ_WITH_BUFFER_SIZE`, `ADDITIONAL_RSS_MODES`, `RSS_MODE`, `RSS_SELECTABLE_TABLE_SIZE`, and default RSS limits when V9 is unavailable.
- Firmware/platform semantics for Huntington, Medford, Medford2, EF100 and later, MAE, vDPA, TSA, CTPIO, EVB, Onload, and Snapper test behavior.

## Risks And Edge Cases

- Versioned capability responses are append-only but not interchangeable. Consumers must check actual response length before reading V2/V3/V7/V8/V9 tail fields.
- Several enum values are aliases or reused across firmware variants, for example `FULL_FEATURED` and deprecated `VSWITCH`, and telemetry/test variants sharing value `0x1`. Code must interpret values in the correct field context.
- PF-to-port and VFs-per-PF arrays use sentinel values in byte-sized fields. Treating them as ordinary port/count values would misconfigure PF/VF topology.
- `INCOMPATIBLE_ASSIGNMENT` is explicitly a forward-compatibility sentinel. Current drivers are instructed to treat it like not assigned, while future drivers may need a new mapping field.
- `MAC_STATS_NUM_STATS` is used to size DMA buffers; undersized buffers cause truncated stats.
- `FILTER_ACTION_MARK_MAX` is only meaningful if the filter mark capability is present.
- RX buffer-size constraints are only relevant when `INIT_RXQ_WITH_BUFFER_SIZE` is set; an empty guaranteed-size list means no concurrent-size limitation.
- VI window mode changes address mapping and CTPIO availability. In 8K mode, CTPIO is not mapped.
- `TEST_RESERVED` is opaque for production drivers; relying on its bits outside test software is fragile.
- RSS V2 allocation requires power-of-two table sizes and shared pool capacity. Allocation can fail due to table-pool pressure, not only context-count exhaustion.
- Fixed 128-byte RSS table commands are invalid for selectable-size table mode. Mixing command families risks truncation or firmware rejection.
- `ADDITIONAL_RSS_MODES` gates use of RSS mode fields. Older firmware may reject `FLAGS > 0xff` with `EINVAL`.
- Toeplitz key comments explicitly note unresolved endianness issues.
- The chunk ends inside the `MC_CMD_RSS_CONTEXT_GET_FLAGS_OUT` explanatory comment, so the complete output field breakdown is unresolved here.

## Unresolved Cross-Chunk References

- The beginning of `MC_CMD_GET_CAPABILITIES_V2_OUT` and earlier capability versions are outside this chunk.
- The remainder of `MC_CMD_RSS_CONTEXT_GET_FLAGS_OUT` appears after line 15708.
- Definitions for `RSS_MODE`, MCDI error values, command dispatch helpers, and field extraction macros are not visible in this chunk.
- Actual Linux driver call sites that consume these constants are outside this header chunk and are needed to confirm runtime sequencing and compatibility checks.
- Firmware behavior for obsolete/test-only v-switch/v-port types, TSA message handling, Snapper test semantics, and platform-specific firmware IDs is only hinted by comments here.
