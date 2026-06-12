# Chunk Research: chunk_12c040c90126_0004

Source: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`  
Line range: 15425-19483

## Scope

This chunk is part of the generated Solarflare/SFC MCDI protocol header. It starts in the middle of `MC_CMD_GET_CAPABILITIES_V5_OUT`, then defines the complete versioned output layouts for `MC_CMD_GET_CAPABILITIES_V6_OUT` through `MC_CMD_GET_CAPABILITIES_V12_OUT`, and ends at the beginning of the `MC_CMD_V2_EXTN` extended-command encapsulation header.

The file content in this range is declarative protocol ABI data: C preprocessor constants for command IDs, message lengths, field byte offsets, field lengths, bit positions, bit widths, and enum values. There are no executable functions, branches, loops, or mutable C objects in this chunk.

## APIs And Wire Layouts

### `MC_CMD_GET_CAPABILITIES_V5_OUT` tail

The chunk begins inside the `FLAGS2` bitfield and fixed tail of `MC_CMD_GET_CAPABILITIES_V5_OUT`. Visible definitions cover:

- `FLAGS2` capability bits at byte offset 20, including TSO v2/v3, encapsulated TSO v2, EVQ timer control, cut-through event/RX, TX VFIFO ULL mode, MAC stats 40G TX size bins, init EVQ variants, TX/RX timestamp and sniff support, NVRAM verify-result reporting/polling, MCDI background/doorbell-return support, CTPIO, TSA support/bound state, adapter authentication, filter action flag/mark, equal-stride super-buffer/packed-stream aliasing, L3XUDP support, no-TX-checksum firmware subvariant, VI spreading, RXDP HLB idle, RXQ creation options, bundle update, and dynamic sensors.
- Fixed response fields after `FLAGS2`: `TX_TSO_V2_N_CONTEXTS`, `PFS_TO_PORTS_ASSIGNMENT[16]`, `NUM_VFS_PER_PF[16]`, `NUM_VIS_PER_PORT[4]`, descriptor cache sizes, PIO buffer counts/sizes, `VI_WINDOW_MODE`, VFIFO stuffing limits, `MAC_STATS_NUM_STATS`, and `FILTER_ACTION_MARK_MAX`.
- PF mapping special values: `ACCESS_NOT_PERMITTED` (`0xff`), `PF_NOT_PRESENT` (`0xfe`), `PF_NOT_ASSIGNED` (`0xfd`), and `INCOMPATIBLE_ASSIGNMENT` (`0xfc`).
- `VI_WINDOW_MODE` enum values: 8K, 16K, and 64K VI windows. The comments state CTPIO is not mapped in 8K mode and is at offset 12K in 16K/64K modes.

The V5 layout is already in progress before this chunk, so its length and first-word fields are cross-chunk dependencies.

### `MC_CMD_GET_CAPABILITIES_V6_OUT`

`MC_CMD_GET_CAPABILITIES_V6_OUT_LEN` is 148 bytes. It repeats the earlier capabilities schema with:

- `FLAGS1` at offset 0: virtual port, TX striping, vAdaptor, EVB, preboot attach, RX event merging, enhanced MAC, MAC security, RSS modes, QBB, packed stream, VLAN insertion/stripping, TSO, RX prefix options, timestamping, batching, multicast filter chaining, PM/RXDP counters, scatter disable, loopback, EVB, and VXLAN/NVGRE.
- RX and TX DPCPU firmware ID fields at offsets 4 and 6, with standard, low-latency, packed-stream, rules-engine, DPDK, BIST, and test firmware enum values.
- RXPD/TXPD firmware version words at offsets 8 and 10, split into 12-bit revision and 4-bit type.
- RXPD/TXPD firmware type enums including reserved, first-packet, telemetry, Siena-compatible, full-featured/vswitch alias, low-latency, layer2 performance, rules engine, L3XUDP, DPDK, and GUE/test encapsulation variants.
- Hardware and license capability words at offsets 12 and 16.
- `FLAGS2` at offset 20 and the same fixed fields as V5.
- New V6 tail: `GUARANTEED_RX_BUFFER_SIZES[16]` at offset 84, each 4 bytes. Comments tie this to `INIT_RXQ_WITH_BUFFER_SIZE` and state that an empty list means no concurrent buffer-size limitations.

### `MC_CMD_GET_CAPABILITIES_V7_OUT`

`MC_CMD_GET_CAPABILITIES_V7_OUT_LEN` is 152 bytes. It carries forward V6 fields and adds `FLAGS3` at offset 148. The visible `FLAGS3` bits are:

- `WOL_ETHERWAKE`
- `RSS_EVEN_SPREADING`
- `RSS_SELECTABLE_TABLE_SIZE`
- `MAE_SUPPORTED`
- `VDPA_SUPPORTED`
- `RX_VLAN_STRIPPING_PER_ENCAP_RULE`
- `EXTENDED_WIDTH_EVQS_SUPPORTED`
- `UNSOL_EV_CREDIT_SUPPORTED`
- `ENCAPSULATED_MCDI_SUPPORTED`
- `EXTERNAL_MAE_SUPPORTED`
- `NVRAM_UPDATE_ABORT_SUPPORTED`
- `MAE_ACTION_SET_ALLOC_V2_SUPPORTED`
- `RSS_STEER_ON_OUTER_SUPPORTED`
- `MAE_ACTION_SET_ALLOC_V3_SUPPORTED`
- `DYNAMIC_MPORT_JOURNAL`
- `CLIENT_CMD_VF_PROXY`
- `LL_RX_EVENT_SUPPRESSION_SUPPORTED`
- `CXL_CONFIG_ENABLE`

Comments state this third flag word is absent on older firmware and callers must check response length before reading it.

### `MC_CMD_GET_CAPABILITIES_V8_OUT`

`MC_CMD_GET_CAPABILITIES_V8_OUT_LEN` is 160 bytes. It carries forward V7 and adds `TEST_RESERVED` at offset 152, length 8, split into low/high 32-bit halves with bitbase labels 1216 and 1248.

The comments explicitly mark this as test-specific capability communication for host-side test software and say production drivers should treat it as opaque.

### `MC_CMD_GET_CAPABILITIES_V9_OUT`

`MC_CMD_GET_CAPABILITIES_V9_OUT_LEN` is 184 bytes. It carries forward V8 and adds RSS resource sizing fields:

- `RSS_MIN_INDIRECTION_TABLE_SIZE` at offset 160.
- `RSS_MAX_INDIRECTION_TABLE_SIZE` at offset 164.
- `RSS_MAX_INDIRECTION_QUEUES` at offset 168 for exclusive mode.
- `RSS_MAX_EVEN_SPREADING_QUEUES` at offset 172.
- `RSS_NUM_CONTEXTS` at offset 176.
- `RSS_TABLE_POOL_SIZE` at offset 180.

The comments define constraints that consumers need to enforce or expose: indirection table sizes must be powers of two, exclusive mode has configurable table and key, even-spreading mode has no indirection table but does have configurable key, and table-backed contexts also depend on common pool availability.

### `MC_CMD_GET_CAPABILITIES_V10_OUT`

`MC_CMD_GET_CAPABILITIES_V10_OUT_LEN` is 192 bytes. It carries forward V9 and adds queue-size capability bitmaps:

- `SUPPORTED_QUEUE_SIZES` at offset 184: bit `N` means queue size `2**N` is valid, but availability can still fail because only a limited number of different queue sizes may coexist.
- `GUARANTEED_QUEUE_SIZES` at offset 188: same bitmap format, but queue creation with these sizes should not fail due to requested-size unavailability.

### `MC_CMD_GET_CAPABILITIES_V11_OUT`

`MC_CMD_GET_CAPABILITIES_V11_OUT_LEN` is 196 bytes. It carries forward V10 and adds:

- `INDIRECT_MAP_INDEX_COUNT` at offset 192, length 4, described as the number of available indirect memory maps.

### `MC_CMD_GET_CAPABILITIES_V12_OUT`

`MC_CMD_GET_CAPABILITIES_V12_OUT_LEN` is 204 bytes. It carries forward V11 and adds:

- `NUM_VIS_PER_PORT2[4]` at offset 196, element length 2. This provides VI counts for external ports 4-7; ports 0-3 remain in `NUM_VIS_PER_PORT`.

The comments on earlier `NUM_VIS_PER_PORT` fields also point to this V12 tail for devices with more than four ports.

### `MC_CMD_V2_EXTN`

The chunk begins the next command section:

- `MC_CMD_V2_EXTN` command ID is `0x7f`.
- `MC_CMD_V2_EXTN_IN_LEN` is 4 bytes.
- The 32-bit input header is split into:
  - `EXTENDED_CMD`, bits 0-14.
  - `UNUSED`, bit 15.
  - `ACTUAL_LEN`, bits 16-25, described as the actual length of the encapsulated command, not present in the v1 header.
  - `UNUSED2`, bits 26-27.
  - `MESSAGE_TYPE`, bits 28-31.
- Visible message type enum values are `MCDI_MESSAGE_TYPE_MC` (`0x0`) and `MCDI_MESSAGE_TYPE_TSA` (`0x1`).

The chunk ends inside the comment for the next message type, platform management. The corresponding `PLATFORM` enum value is not within this line range.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is imposed by MCDI clients parsing firmware responses:

- Callers issue `MC_CMD_GET_CAPABILITIES` and interpret the returned buffer according to its actual length/version.
- Comments repeatedly require length checks before reading fields added in later versions, such as `FLAGS2`, `FLAGS3`, `TEST_RESERVED`, RSS sizing fields, queue-size bitmaps, indirect map count, and `NUM_VIS_PER_PORT2`.
- Feature bits gate later command usage. Examples visible in comments include `FILTER_ACTION_MARK` gating `FILTER_ACTION_MARK_MAX`, `INIT_RXQ_WITH_BUFFER_SIZE` gating required RX buffer size selection, and `RSS_SELECTABLE_TABLE_SIZE`/RSS sizing fields gating RSS context configuration decisions.
- `MC_CMD_V2_EXTN` provides an encapsulation dispatch header: firmware or transport code will read `EXTENDED_CMD`, `ACTUAL_LEN`, and `MESSAGE_TYPE` to route and size extended MCDI commands.

## State And Data Model

The state represented here is firmware-reported NIC capability state, not host-owned mutable state. Major state groups are:

- Capability bitsets: `FLAGS1`, `FLAGS2`, and from V7 onward `FLAGS3`.
- Firmware identity: RX/TX DPCPU firmware IDs and RXPD/TXPD firmware version/type encodings.
- Hardware/license masks: `HW_CAPABILITIES` and `LICENSE_CAPABILITIES`.
- PF/VF/port topology: PF-to-port assignment array, VFs per PF, VIs per port 0-3, and V12 VIs per port 4-7.
- Queue and descriptor resources: RX/TX descriptor cache sizes, RX buffer-size guarantees, supported/guaranteed queue sizes, and RSS resources.
- PIO/CTPIO/VFIFO resources: PIO buffer count/size, VI window mode, VFIFO stuffing vFIFO and CP buffer counts.
- Filtering and stats limits: MAC stats count and maximum filter mark value.
- Test-only opaque state: V8+ `TEST_RESERVED`.
- Extended MCDI routing state: `MC_CMD_V2_EXTN_IN_MESSAGE_TYPE` and embedded command length/number.

## Dependencies

This chunk depends on protocol and driver code outside the line range for meaningful use:

- Earlier `GET_CAPABILITIES` definitions define the base command, input request, V2-V5 starts, and likely unversioned aliases consumed by driver helpers.
- Later code and command definitions consume many advertised capabilities: EVQ/RXQ/TXQ initialization, RSS context allocation, filter operations, MAE actions, NVRAM update flows, PIO buffer link/unlink, vDPA, CXL, TSA, and encapsulated MCDI.
- Macros such as `MC_CMD_FILTER_OP_V3/MATCH_MARK_VALUE`, `GET_CAPABILITIES_OUT_V2`, and `INIT_RXQ_WITH_BUFFER_SIZE` are referenced in comments but defined elsewhere.
- Constants such as `SRIOV_CTG_*` appear immediately after this chunk in later command sections, but are not needed by definitions inside this range.
- Host-side accessors must understand the generated macro convention: `_OFST` byte offsets, `_LEN` byte lengths, `_LBN` least-bit numbers, `_WIDTH` bit widths, and `_NUM` array element counts.

## Risks And Edge Cases

- Response-length handling is critical. Many fields are explicitly absent on older firmware; reading them without checking the actual response length can misparse short responses or use uninitialized memory.
- Versioned layouts are mostly repeated by copy generation. A consumer that mixes macros from different versions may read the same semantic field at a compatible offset today but still create brittle code as future versions extend the tail.
- Some semantic aliases share bit positions or enum values. Examples visible here include `INIT_EVQ_TYPE_SUPPORTED` and `INIT_EVQ_V2` at the same bit, `EQUAL_STRIDE_SUPER_BUFFER` and `EQUAL_STRIDE_PACKED_STREAM` at the same bit, `FULL_FEATURED` and deprecated `VSWITCH` firmware type aliases, and telemetry/first-packet values reusing `0x1` in development contexts.
- PF mapping fields use high-byte sentinel values. Treating them as normal port numbers or VF counts would misconfigure topology; the comment says `INCOMPATIBLE_ASSIGNMENT` should be treated like `PF_NOT_ASSIGNED` by current/old drivers.
- The RSS table-size fields require powers of two and are resource-pool constrained. A value advertised as supported does not alone guarantee all RSS contexts can be allocated concurrently.
- Queue size support differs from queue size guarantee. `SUPPORTED_QUEUE_SIZES` can still fail due to concurrent-size limitations, while `GUARANTEED_QUEUE_SIZES` is stronger.
- `TEST_RESERVED` is explicitly opaque for production drivers. Depending on individual bits would bind production behavior to test-only firmware details.
- `MC_CMD_V2_EXTN_IN_ACTUAL_LEN` is only 10 bits wide. Encapsulated-command sizing must stay within that field and should be validated against transport and buffer limits.
- The chunk ends mid-comment for the platform `MESSAGE_TYPE`; any parser/research merge should avoid concluding the platform type is absent from the protocol solely from this chunk.

## Unresolved Cross-Chunk References

- Start of `MC_CMD_GET_CAPABILITIES_V5_OUT`: the length, `FLAGS1`, firmware IDs, and earlier fields are before line 15425.
- Full `MC_CMD_GET_CAPABILITIES` command definition and input request are outside this chunk.
- Definitions for V2-V4 capability responses, mentioned by comments and likely sharing the same base layout, are outside this chunk.
- The `MC_CMD_V2_EXTN_IN_MCDI_MESSAGE_TYPE_PLATFORM` definition is introduced by a comment within this chunk but its actual macro is after line 19483.
- Commands and fields gated by the advertised bits, such as filter mark actions, MAE action-set allocation versions, RSS context operations, RXQ buffer-size initialization, NVRAM update abort/verify flows, encapsulated MCDI, TSA, and CXL configuration, are outside this chunk.
- The next command section after `MC_CMD_V2_EXTN` begins with PIO buffer linking, but it is outside the requested range and should be researched separately.
