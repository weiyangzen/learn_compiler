# Chunk Research: chunk_5f0116307b43_0003

Source path: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`
Line range: 10732-15424

## Scope

This chunk is a generated MCDI protocol-definition section. It exports C preprocessor constants for Solarflare/SFC firmware command IDs, privilege categories, request and response lengths, byte offsets, bit positions, widths, enum values, and variable-length array helpers. It contains no executable C functions; its "APIs" are the ABI macros consumed by driver code that constructs and decodes MCDI messages.

The chunk starts in the NVRAM partition type enum tail, then defines several small shared structures, then covers queue initialization/teardown commands, filter operations, parser-dispatcher queries, VI and SR-IOV resource commands, PIO buffer commands, VI TLP processing commands, and the beginning-to-middle of the `MC_CMD_GET_CAPABILITIES` response family. The chunk ends inside `MC_CMD_GET_CAPABILITIES_V5_OUT`, so the V5 capabilities response is incomplete in this chunk.

## APIs And Protocol Surfaces

### Shared Structure And Enum Macros

- NVRAM partition type constants at the start of the chunk cover SUC/SoC flash, update, auto-routing, bootloader, reserved, recovery map/FPT, and real partition map/FPT aliases. These are tail definitions from a larger enum that begins in an earlier chunk.
- `LICENSED_APP_ID` is a 4-byte bitmask-style structure defining licensed application IDs such as Onload, PTP, SolarCapture variants, SolarSecure, TCP Direct, low latency, and dashboard/trading analytics features.
- `LICENSED_V3_FEATURES` is an 8-byte licensed firmware feature mask with low/high 32-bit accessors and one-bit capabilities for RX cut-through, PIO, EVQ timer, clock, RX/TX timestamps, RX/TX sniffing, proxy filter operations, and event cut-through.
- `TX_TIMESTAMP_EVENT` is a 6-byte event payload layout with low/high 16-bit timestamp data and an 8-bit TX event type. It distinguishes ordinary completions, CTPIO completions/timestamps, and normal TX timestamp low/high halves.
- `RSS_MODE` is a 1-byte structure whose low 4 bits select RSS hash fields: source address, destination address, source port, and destination port.

### Event Queue Commands

- `MC_CMD_INIT_EVQ` (`0x80`, `SRIOV_CTG_GENERAL`) sets up an event queue backed by one or more 4 KiB host memory pages.
- `MC_CMD_INIT_EVQ_IN` is variable-length: `36 + 8 * num`, with 1-64 DMA addresses. It includes queue size, function-local instance, timer load/reload, flags, timer mode, target EVQ or IRQ union at offset 24, counter mode, counter threshold, and 64-bit page addresses.
- `MC_CMD_INIT_EVQ_V2_IN` keeps the same base layout and adds flag-type policy bits (`MANUAL`, `LOW_LATENCY`, `THROUGHPUT`, `AUTO`) plus `EXT_WIDTH`. The comments state firmware may override selected flags based on licenses and firmware variant.
- `MC_CMD_INIT_EVQ_V3_IN` is fixed length 556 and extends V2 with RX and TX merge timeout fields at offsets 548 and 552. These fields are ignored unless the corresponding RX/TX merge flags are set.
- `MC_CMD_INIT_EVQ_OUT` returns only an IRQ number when interrupting was requested. V2/V3 outputs return IRQ plus actual card-applied flags for cut-through, RX merge, TX merge, and forced RXQ event merging.
- `MC_CMD_FINI_EVQ` (`0x83`) tears down an event queue by instance. The comment requires all DMAQs or EVQs pointing at it to be torn down first, or firmware fails with `EBUSY`.

### Receive Queue Commands

- `MC_CMD_INIT_RXQ` (`0x81`, `SRIOV_CTG_GENERAL`) sets up a receive queue backed by 4 KiB host memory pages.
- Legacy `MC_CMD_INIT_RXQ_IN` is variable-length: `28 + 8 * num`, with 1-28 DMA addresses for MCDI v1 and up to 124 for MCDI2. It includes size, target EVQ, event label, instance, flags, owner ID, port ID, and DMA page addresses.
- `MC_CMD_INIT_RXQ_EXT_IN` is fixed length 544 and adds extended RX flags and modes. Important fields include `DMA_MODE` (`SINGLE_PACKET`, `PACKED_STREAM`, `EQUAL_STRIDE_SUPER_BUFFER`), snapshot mode/length, packed stream buffer size, outer class reporting, forced event merging, no continuation events, and event suppression. It permits zero DMA addresses and up to 64 addresses.
- `MC_CMD_INIT_RXQ_V3_IN` extends the RXQ request to 560 bytes with equal-stride super-buffer parameters: packet buffers per bucket, max DMA length, packet stride, and head-of-line block timeout.
- `MC_CMD_INIT_RXQ_V4_IN` extends to 564 bytes for QDMA/Riverhead with `BUFFER_SIZE_BYTES` overlaid on the V4 data field. Comments describe current Riverhead buffer-size limits and required zero value on non-QDMA platforms.
- `MC_CMD_INIT_RXQ_V5_IN` extends to 568 bytes with `RX_PREFIX_ID`, obtained via `MC_CMD_GET_RX_PREFIX_ID`, to request non-default packet prefix formats.
- RXQ init outputs for legacy, EXT, V3, V4, and V5 are all zero-length responses.
- `MC_CMD_FINI_RXQ` (`0x84`) tears down a receive queue by instance.

### Transmit Queue Commands

- `MC_CMD_INIT_TXQ` (`0x82`, `SRIOV_CTG_GENERAL`) sets up a transmit queue.
- Legacy `MC_CMD_INIT_TXQ_IN` is variable-length: `28 + 8 * num`, with 1-28 DMA addresses for MCDI v1 and up to 124 for MCDI2. It includes size, target EVQ, event label, instance, flags, owner ID, port ID, and DMA page addresses.
- TX flags cover buffer mode, IP/TCP checksum disable, TCP/UDP-only behavior, CRC mode, timestamping, pacer bypass, and inner IP/TCP checksum enable.
- `MC_CMD_INIT_TXQ_EXT_IN` is fixed length 544 and adds TSOV2, CTPIO, CTPIO threshold, M2M D2C, descriptor proxy, absolute target EVQ selection, and Qbb flow-control fields. It permits zero DMA addresses and up to 64 addresses.
- `MC_CMD_INIT_TXQ_OUT` is zero-length.
- `MC_CMD_FINI_TXQ` (`0x85`) tears down a transmit queue by instance.

### Event Injection And Proxying

- `MC_CMD_DRIVER_EVENT` (`0x86`) generates a 64-bit driver-supplied event on a target EVQ belonging to the issuing function. The request carries EVQ handle and low/high halves of event data; response is zero-length.
- `MC_CMD_PROXY_CMD` (`0x5b`, `SRIOV_CTG_ADMIN`) proxies an arbitrary MCDI command for another function subject to security rules. The request target packs PF and VF fields, with `VF_NULL` as `0xffff`. The proxied command follows immediately after the proxy header in the host buffer or UART stream.

### Filter Operations

- `MC_CMD_FILTER_OP` (`0x8a`, `SRIOV_CTG_GENERAL`) is a multiplexed filter command.
- Base `MC_CMD_FILTER_OP_IN` is 108 bytes. It supports insert, remove, subscribe, unsubscribe, and replace operations. Inputs include an opaque handle for removal/unsubscription, port ID, match-fields bitmask, RX destination, RX queue, RX mode, RX context, TX domain/destination, and outer packet match fields for MACs, ports, EtherType, VLAN tags, IP protocol, firmware-defined fields, and 16-byte source/destination IP values.
- Base match flags include source/destination IP, source/destination MAC, source/destination port, EtherType, inner/outer VLAN, IP protocol, firmware-defined registers, unknown IPv4 multicast, unknown multicast, and unknown unicast.
- RX destinations include drop, host, MC, and TXDP loopback destinations. RX modes include simple queue delivery, RSS, dot1p mapping, and a test-only never-match mode.
- `MC_CMD_FILTER_OP_EXT_IN` is 172 bytes and extends filtering for VXLAN/NVGRE/Geneve-style encapsulated traffic on Medford. It adds `VNI_OR_VSID`, inner-frame match bits and inner-frame fields, plus VNI/VSID type selectors.
- `MC_CMD_FILTER_OP_V3_IN` is 180 bytes and extends the EXT layout for EF100 and DPDK rte_flow use. It carries inner-frame fields plus `MATCH_ACTION_FLAGS` / deprecated overlapping `MATCH_ACTION` at offset 172 and `MATCH_MARK_VALUE` at offset 176.
- The action flag logic can set or bitwise-OR a user flag and user mark; it also supports VLAN stripping. Deprecated `MATCH_ACTION` values include none, FLAG, and MARK. Comments state unsupported actions can fail with `ENOTSUP`, and too-large mark values fail with `EINVAL` relative to a capability maximum.
- `MC_CMD_FILTER_OP_OUT` and `MC_CMD_FILTER_OP_EXT_OUT` both return the operation and an opaque 64-bit filter handle. The all-ones handle is guaranteed invalid.

### Parser-Dispatcher Discovery

- `MC_CMD_GET_PARSER_DISP_INFO` (`0xe4`, `SRIOV_CTG_GENERAL`) discovers parser-dispatcher properties.
- Input operation values request supported RX matches, insertion restrictions, Medford-only SolarSecure security rule info, supported encapsulated RX matches, supported VNIC encapsulation rule matches, supported VNIC encapsulation types, and supported low-latency RX matches.
- The generic output returns an operation echo, count, and variable-length sorted supported-match array.
- Restriction output returns a filter insertion restriction bitfield, currently including destination-IP multicast-only.
- Security-rule info output returns a provisional Medford-only rules version plus subnet-map and port-range map dimensions and valid ID ranges.
- VNIC encapsulation match output returns supported match flags for `MC_CMD_VNIC_ENCAP_RULE_ADD`.
- Supported VNIC encapsulation types output reports VXLAN, NVGRE, Geneve, and L2GRE bit support.

### Port, VI, SR-IOV, PIO, And TLP Commands

- `MC_CMD_GET_PORT_ASSIGNMENT` (`0xb8`) returns the current PCI function's network port assignment, with `NULL_PORT` (`0xffffffff`) for no assigned port.
- `MC_CMD_ALLOC_VIS` (`0x8b`) allocates a requested min/max count of VIs. Legacy output returns VI count and absolute VI base; EXT output also returns `VI_SHIFT`.
- `MC_CMD_FREE_VIS` (`0x8c`) frees all VIs for the function. The comment says linked PIO buffers are unlinked but not freed.
- `MC_CMD_GET_SRIOV_CFG` (`0xba`) returns current VF count, max VF count, enabled flag, VF RID offset, and VF stride for the PF.
- `MC_CMD_ALLOC_PIOBUF` (`0x8f`, `SRIOV_CTG_ONLOAD`) allocates a push I/O buffer and returns a handle.
- `MC_CMD_FREE_PIOBUF` (`0x90`, `SRIOV_CTG_ONLOAD`) frees a push I/O buffer by handle.
- `MC_CMD_GET_VI_TLP_PROCESSING` (`0xb0`) returns TLP steering/ordering settings for a queue handle. V2 output packs TPH tags, relaxed ordering, packet-data relaxed ordering alias, ID-based ordering, no-snoop, TPH enable, and sync-data relaxed ordering bits.
- `MC_CMD_SET_VI_TLP_PROCESSING` (`0xb1`) sets the same data for a queue handle. Comments require DMA privilege and current VI ownership/ancestry; low-latency queues require this after allocation but before initialization because TLP options are fixed once a queue is initialized.

### Capabilities Query

- `MC_CMD_GET_CAPABILITIES` (`0xbe`, `SRIOV_CTG_GENERAL`) reports inherent device capabilities, distinct from current NVRAM configuration.
- The base input is zero-length. The base output is 20 bytes and includes `FLAGS1`, RX/TX DPCPU firmware IDs, RX/TX parser-dispatcher firmware version/type fields, hardware capabilities, and licensed capabilities.
- `FLAGS1` appears consistently across base and V2-V5 layouts in this chunk, with bits for vport reconfigure, TX striping, vadaptor query, EVB port VLAN restriction, preboot attach, RX forced event merging, enhanced MAC setting, unknown unicast filter multi-recipient behavior, MAC-setting while filters are installed, TX MAC security filtering, additional RSS modes, QBB, RX packed stream variants, limited RSS, FCS inclusion, VLAN insertion/stripping, TSO, RX prefix lengths, RX timestamp/batching, multicast filter chaining, PM/RXDP counters, scatter disable, multicast UDP loopback, EVB, and VXLAN/NVGRE.
- RX/TX DPCPU and RXPD/TXPD firmware enum sets include standard, low-latency, packed-stream/high-packet-rate, rules-engine, DPDK, BIST, development/test images, and custom/prototype variants. Some enum numeric values are intentionally reused as deprecated or platform-specific aliases.
- `MC_CMD_GET_CAPABILITIES_V2_OUT` is 72 bytes and adds `FLAGS2`, TSOv2 context count, PF-to-port assignment array, VF count per PF array, VI count per port, RX/TX descriptor cache sizes, PIO buffer count, and PIO buffer size.
- `FLAGS2` includes TX TSO v2 and encapsulated TSO v2, EVQ timer control, event/RX cut-through, TX VFIFO ULL mode, 40G TX size-bin stats, INIT_EVQ type/V2 support aliases, TX MAC timestamping, TX timestamping, RX/TX sniff, NVRAM verify-result reporting, MCDI background and doorbell return, CTPIO, TSA support/bound, adapter authentication, filter action flag/mark, equal-stride super-buffer and deprecated equal-stride packed-stream aliases, L3XUDP support, no-TX-checksum subvariant, VI spreading, RXDP head-of-line blocking idle support, init-RXQ no-continuation-event support, init-RXQ buffer-size support, bundle update support, TSOv3, dynamic sensors, and NVRAM update poll-verify result.
- `MC_CMD_GET_CAPABILITIES_V3_OUT` is 76 bytes and adds VI window mode and VFIFO stuffing capacity fields.
- `MC_CMD_GET_CAPABILITIES_V4_OUT` is 78 bytes and adds `MAC_STATS_NUM_STATS`, the number of MAC statistics entries including the final generation-end entry. Comments warn that MAC stats DMA buffers shorter than this count times 8 bytes return truncated arrays.
- `MC_CMD_GET_CAPABILITIES_V5_OUT` begins at line 15161 and is declared as 84 bytes. In this chunk, only its repeated `FLAGS1`, firmware IDs/version fields, hardware/license capability fields, and the first four `FLAGS2` bits (`TX_TSO_V2`, `TX_TSO_V2_ENCAP`, `EVQ_TIMER_CTRL`, `EVENT_CUT_THROUGH`) are visible before the chunk ends.

## Control Flow And Lifecycles

Although this header has no runtime control flow, the comments define expected command sequencing:

- VI allocation precedes queue creation: `MC_CMD_ALLOC_VIS` gives a VI count/base, and INIT_EVQ/INIT_RXQ/INIT_TXQ use function-local queue instances that must belong to the current VI user.
- Event queues are foundational: RXQ and TXQ target an EVQ created by `MC_CMD_INIT_EVQ`, while `MC_CMD_DRIVER_EVENT` injects events into an existing EVQ.
- Queue teardown has dependency order: RXQs/TXQs and any dependent EVQs must be torn down before their target EVQ can be destroyed, otherwise `MC_CMD_FINI_EVQ` can fail with `EBUSY`.
- Low-latency TLP overrides must be set before queue initialization. `MC_CMD_SET_VI_TLP_PROCESSING` comments state low-latency queues require setting TLP processing after allocation and before queue init; values are fixed after initialization.
- Filter lifecycle is insert/subscribe to obtain a handle, then remove/unsubscribe/replace using that opaque handle. Replace can change the handle, so callers must use the response handle rather than assuming handle stability.
- Parser-dispatcher discovery is a prerequisite for portable filter construction: supported match sets and restrictions decide which `MC_CMD_FILTER_OP` match fields are valid.
- Capability discovery gates later commands and fields. Examples visible in this chunk include event queue type support, event merge behavior, CTPIO, TSO variants, equal-stride RX modes, filter action marks, RXQ buffer-size support, MAC stats sizing, and VI window mode.

## State And Data Ownership

- This chunk models firmware-managed state rather than driver-owned C objects. The driver passes encoded command buffers and receives firmware responses.
- Queue state includes EVQ/RXQ/TXQ instances, backing DMA page lists, event labels, target EVQs, timer and merge settings, RX/TX behavior flags, owner IDs, port IDs, and queue-specific QDMA/RX-prefix metadata.
- Resource state includes allocated VIs, PIO buffer handles, SR-IOV VF topology, port assignment, and per-VI TLP processing overrides.
- Filter state is identified by opaque 64-bit handles. The host must not infer handle structure; all-ones is reserved invalid.
- Capability state is snapshot data returned by firmware. Several comments require length checks before reading newer fields because older firmware may return shorter capability responses.
- Several fields are unions or aliases: EVQ target/IRQ at offset 24, RXQ V4/V5 `V4_DATA` and `BUFFER_SIZE_BYTES` at offset 560, TX/RX firmware type aliases, equal-stride super-buffer and deprecated equal-stride packed-stream aliases, and filter action flags overlapping deprecated match action.

## Dependencies And External References

- The macros depend on MCDI packing conventions defined elsewhere in the file and driver tree: `_OFST`, `_LEN`, `_LBN`, `_WIDTH`, `_NUM`, `_MINNUM`, `_MAXNUM`, and `*_LEN(num)` are consumed by message packing/unpacking helpers.
- Privilege categories such as `SRIOV_CTG_GENERAL`, `SRIOV_CTG_ADMIN`, and `SRIOV_CTG_ONLOAD` are defined outside this chunk.
- Queue ownership comments refer to `MC_CMD_SET_VI_USER`, which is outside this chunk.
- RX/TX queue and filter fields refer to V-adaptors, RSS contexts, dot1p mappings, low-latency queues, and queue handles allocated or described by other commands (`MC_CMD_RSS_CONTEXT_ALLOC`, `MC_CMD_DOT1P_MAPPING_ALLOC`, `MC_CMD_ALLOC_LL_QUEUES`).
- RX prefix selection refers to `MC_CMD_GET_RX_PREFIX_ID`, outside this chunk.
- VNIC encapsulation discovery refers to `MC_CMD_VNIC_ENCAP_RULE_ADD`, outside this chunk.
- Filter action mark limits refer to `MC_CMD_GET_CAPABILITIES_V5/FILTER_ACTION_MARK_MAX`, but that field is not visible in this chunk because V5 capabilities continues past line 15424.
- Comments reference firmware/platform documents such as SF-119419-TC, SF-114946-SW, SF-115995-SW, and SF-119495-PD, plus platform names Huntington, Medford, Medford2, EF100, Riverhead, and X4.

## Risks And Edge Cases

- ABI drift risk is high because the definitions are fixed offsets and lengths shared with firmware. Any manual change to offsets, lengths, enum values, or aliases can break command encoding.
- Variable-length message helpers require strict bounds checks. Legacy queue init permits different maximum DMA address counts under MCDI2, and callers must choose the right max for the transport.
- Capability response parsing must check response length before reading newer fields. Comments explicitly mark `FLAGS2` and TSOv2 context fields as absent on older firmware.
- Several features are firmware-variant or license dependent. EVQ V2/V3 flag type modes allow firmware override based on licenses/variants; RX equal-stride mode is documented as DPDK-only; filter actions can fail with `ENOTSUP`; mark values can fail with `EINVAL`.
- Queue initialization fields have mode-dependent validity. RX snapshot length, equal-stride parameters, event merge timeouts, QDMA buffer size, RX prefix ID, packed-stream constraints, and target EVQ equality constraints are ignored or invalid unless matching flags/modes are selected.
- Teardown ordering matters. Destroying an EVQ before dependent RXQs/TXQs/EVQs can return `EBUSY`.
- Opaque handles must remain opaque. Filter handles and PIO buffer handles should not be decoded by host code.
- Alias fields can lead to double interpretation if callers do not respect comments: `EQUAL_STRIDE_PACKED_STREAM` is deprecated aliasing equal-stride super-buffer, RX/TX parser-dispatcher firmware enum values have deprecated aliases, and `MATCH_ACTION` overlaps `MATCH_ACTION_FLAGS`.
- The chunk begins and ends in the middle of larger definitions. NVRAM partition enum context is incomplete at the start, and `MC_CMD_GET_CAPABILITIES_V5_OUT` is incomplete at the end.

## Unresolved Cross-Chunk References

- Earlier chunks are needed for the full `NVRAM_PARTITION_TYPE` enum, common MCDI structures, field-packing conventions, error codes such as `EINVAL`/`ENOTSUP`/`EBUSY`, and privilege category definitions.
- Earlier/later chunks are needed to map where Linux driver code uses these macros, especially queue setup, filter management, capabilities probing, PIO, and VI allocation paths.
- Later chunks are needed to finish `MC_CMD_GET_CAPABILITIES_V5_OUT`, including any fields after `EVENT_CUT_THROUGH` and the referenced `FILTER_ACTION_MARK_MAX`.
- Later chunks are needed for commands referenced but not defined here: `MC_CMD_GET_RX_PREFIX_ID`, `MC_CMD_VNIC_ENCAP_RULE_ADD`, `MC_CMD_ALLOC_LL_QUEUES`, and any newer capability response versions beyond V5.
- External firmware documentation would be needed to validate semantics for platform-specific modes (Medford-only encapsulated filtering, Riverhead QDMA buffer sizes, DPDK datapath equal-stride mode, and X4 queue-handle behavior) beyond what these comments expose.
