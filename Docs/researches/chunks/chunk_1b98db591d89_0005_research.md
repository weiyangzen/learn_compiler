# Chunk Research: chunk_1b98db591d89_0005

Source path: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`
Line range: 19484-24509

## Scope

This chunk is a generated MCDI protocol-header slice for the Solarflare/SFC Ethernet driver. It contains C preprocessor constants only: command IDs, privilege-category bindings, request/response lengths, field offsets, field sizes, bit positions, enum values, variable-length array formulas, and shared protocol structure layouts. There are no C functions, declarations with storage, executable statements, or include-guard boundaries in this range.

The range starts just after the platform MCDI message-type enum and then defines a broad set of management-controller APIs covering PIO buffers, EVB/vswitch/vport/vadaptor management, RSS contexts, diagnostics/dumps, licensing, parser-dispatcher settings, privilege and link-state controls, tunnel UDP-port acceleration, event-queue timers, client/dynamic-client ownership, virtio queue setup, scheduler-credit checks, and the first major block of MAE (Match-Action Engine) structures and commands. The range ends mid-definition inside `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN`.

## APIs And Data Defined

PIO and EVB/resource-management commands:

- `MC_CMD_LINK_PIOBUF` and `MC_CMD_UNLINK_PIOBUF` link or unlink a push I/O buffer to a TxQ/VI instance, with `SRIOV_CTG_ONLOAD` privilege.
- `MC_CMD_VSWITCH_ALLOC`/`FREE` allocate a v-switch on an upstream port with types such as VLAN, VEB, obsolete VEPA, MUX, and TEST, plus VLAN-tag count and auto-port flag.
- `MC_CMD_VPORT_ALLOC`/`FREE`, `MC_CMD_VPORT_ADD_MAC_ADDRESS`, `MC_CMD_VPORT_DEL_MAC_ADDRESS`, `MC_CMD_VPORT_GET_MAC_ADDRESSES`, and `MC_CMD_VPORT_RECONFIGURE` manage v-port handles, VLAN tag insertion/removal, VLAN restrictions, MAC address lists, and reset-on-reconfigure reporting.
- `MC_CMD_VADAPTOR_ALLOC`/`FREE`, `MC_CMD_VADAPTOR_SET_MAC`, and `MC_CMD_VADAPTOR_QUERY` manage v-adaptors attached to upstream ports, MAC assignment, VLAN stripping/tagging, and query remaining VLAN-tag capacity.
- `MC_CMD_EVB_PORT_ASSIGN` assigns an EVB port to a PF/VF tuple.

RSS commands:

- `MC_CMD_RSS_CONTEXT_ALLOC` and `MC_CMD_RSS_CONTEXT_ALLOC_V2_IN` allocate exclusive, shared, or EF100 even-spreading RSS contexts. V2 adds requested indirection-table size.
- `MC_CMD_RSS_CONTEXT_FREE`, `SET_KEY`, `GET_KEY`, `SET_TABLE`, and `GET_TABLE` manage the opaque RSS context handle, 40-byte Toeplitz key, and 128-entry indirection table.
- `MC_CMD_RSS_CONTEXT_SET_FLAGS` and `GET_FLAGS` define legacy Toeplitz enable bits plus newer per-flow RSS mode nibbles for TCP/UDP/other over IPv4/IPv6.

Diagnostics, function state, KR tuning, and licensing:

- `MC_CMD_GET_CLOCK` returns system and DPCPU frequencies; `MC_CMD_TRIGGER_INTERRUPT` requests an interrupt level.
- `MC_CMD_DUMP_DO` and `MC_CMD_DUMP_CONFIGURE_UNSOLICITED` describe dump source/destination layouts for NVRAM, host memory, host-memory MLI, and UART. These are marked `SRIOV_CTG_INSECURE`.
- `MC_CMD_GET_FUNCTION_INFO` returns PF/VF and V2 also returns `PCIE_INTERFACE`; `MC_CMD_ENABLE_OFFLINE_BIST` enters offline BIST, tears down queues, quiesces the chip, grants exclusive MCDI ownership, and only exits by reboot.
- `MC_CMD_KR_TUNE` defines a multiplexed SerDes tuning API for RXEQ/TXEQ get/set, recalibration, eye plotting, figure of merit reads, and link-training control/commands. It includes many lane-scoped RXEQ/TXEQ parameter IDs for Huntington, Medford, Medford2, and retimer paths.
- `MC_CMD_LICENSING`, `MC_CMD_LICENSING_V3`, and `MC_CMD_GET_LICENSED_APP_STATE` cover license partition update/reporting, key validity counts, self-test result, licensed apps/features masks, and per-application licensed/not-licensed state.

Configuration, privilege, tunnel, and timer commands:

- `MC_CMD_SET_PARSER_DISP_CONFIG` sets parser-dispatcher options for TXQ multicast UDP destination lookup and v-adaptor self-transmission suppression.
- `MC_CMD_GET_WORKAROUNDS` reports implemented/enabled workaround bits corresponding to `MC_CMD_WORKAROUND`.
- `MC_CMD_PRIVILEGE_MASK` reads or conditionally sets a target PF/VF privilege mask, including admin/link/onload/PTP/filter/MAC/VLAN/insecure/TSA/MAE/client-allocation/DMA groups and the `DO_CHANGE` bit.
- `MC_CMD_LINK_STATE_MODE` reads or sets a VF link-state mode: auto, forced up, forced down, or do-not-change.
- `TUNNEL_ENCAP_UDP_PORT_ENTRY` and `MC_CMD_SET_TUNNEL_ENCAP_UDP_PORTS` configure VXLAN/Geneve UDP ports for tunnel parsing; the command can trigger resets and is described as Medford-only.
- `MC_CMD_SET_EVQ_TMR` and `MC_CMD_GET_EVQ_TMR_PROPERTIES` set/query event queue timer load/reload/mode values, with actual rounded/truncated values and register/MCDI/bug35388 timer granularity data.

Client, descriptor-address, scheduler, and VirtIO APIs:

- `CLIENT_HANDLE` defines opaque client handles, including `CLIENT_HANDLE_NULL` and `CLIENT_HANDLE_SELF`.
- `SCHED_CREDIT_CHECK_RESULT` records scheduler instance, node type/level/index, expected credits, and actual credits.
- `MC_CMD_GET_DESC_ADDR_INFO`, `GET_DESC_ADDR_REGIONS`, and `SET_DESC_ADDR_REGIONS` expose flat versus regioned descriptor-address mappings and region base target addresses. These rely on a `DESC_ADDR_REGION` structure defined outside this chunk.
- `MC_CMD_CLIENT_CMD`, `CLIENT_ALLOC`, `CLIENT_FREE`, and `SET_VI_USER` support dynamic clients, proxied commands on behalf of descendants, client tree teardown, and transferring VI user rights.
- `MC_CMD_GET_CLIENT_MAC_ADDRESSES` and `SET_CLIENT_MAC_ADDRESSES` manage permanent client MAC-address hints and describe interaction with EVB/vPort MAC lists and VirtIO vAdaptor behavior.
- `MC_CMD_CHECK_SCHEDULER_CREDITS` reports scheduler credit mismatches or all results for debugging, with request flags and an array of `SCHED_CREDIT_CHECK_RESULT`.
- `MC_CMD_VIRTIO_GET_FEATURES`, `TEST_FEATURES`, `INIT_QUEUE`, `FINI_QUEUE`, and `GET_DOORBELL_OFFSET` define net/block device feature negotiation, queue creation/destruction, migration indices, PASID/MSI-X handling, target VF selection, MAE m-port association, and BAR doorbell offsets.
- `PCIE_FUNCTION` and `MC_CMD_GET_CLIENT_HANDLE` define how callers refer to PCIe PF/VF/interface tuples and obtain a client handle for a function-type client.

MAE structures and commands:

- `MAE_FIELD_FLAGS` defines support-status and classification-affecting flags for match fields.
- `MAE_ENC_FIELD_PAIRS`, `MAE_FIELD_MASK_VALUE_PAIRS`, and `MAE_FIELD_MASK_VALUE_PAIRS_V2` define packed mask/value structures for match fields. They include ingress m-port selector, mark, EtherType, VLANs, Ethernet addresses, IPv4/IPv6 addresses, IP protocol/TOS/TTL/flags, L4 ports, TCP flags, encapsulation type, outer rule ID, encapsulated headers, VNET ID, and V2 extensions. Many payload fields are explicitly big-endian (`*_BE`).
- `MAE_MPORT_SELECTOR` defines stable selectors for assigned m-port, physical port, function, m-port ID, and multihost function forms. `MAE_LINK_ENDPOINT_SELECTOR` combines an m-port selector with a link end and includes a compatibility flat value.
- `MC_CMD_MAE_GET_CAPS`, V2, and V3 report MAE limits and capabilities: match field count, supported encapsulation types, AR and CT counters, counter lists, encap headers, action sets/lists, outer/action rules, priorities, API version, supported counter types, and supported counter counter-widths.
- `MC_CMD_MAE_GET_AR_CAPS` and `GET_OR_CAPS` return field support flags for action-rule and outer-rule match fields.
- `MC_CMD_MAE_COUNTER_ALLOC`/`FREE` allocate/free AR or CT counters and optional counter lists, including generation counts and partial-success free reporting.
- `MC_CMD_MAE_COUNTERS_STREAM_START`, `STOP`, and `GIVE_CREDITS` stream counter packets to an RxQ, with packet size, counter-type mask, V1/V2 compatibility, generation counts by counter type, and optional credit-based packetisation.
- `MC_CMD_MAE_ENCAP_HEADER_ALLOC`/`UPDATE`/`FREE` manage encapsulation metadata headers used by action rules.
- `MC_CMD_MAE_MAC_ADDR_ALLOC`/`FREE` manage MAE MAC-address IDs.
- `MC_CMD_MAE_ACTION_SET_ALLOC` starts defining action-set allocation, including VLAN push/pop, decap, mark, flag, NAT, decrement-IP-TTL, source m-port replacement, self-delivery suppression, RDP replacement flags, net-channel and LACP flags, encap header ID, delivery m-port, counter list/single counter, mark value, and source/destination MAC replacement IDs.
- The chunk ends while defining `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN` flags, after `SUPPRESS_SELF_DELIVERY_OFST`; the remainder of V2 is outside this chunk.

## Control Flow

There is no runtime control flow in this header chunk. The generated constants describe request/response wire formats and resource state transitions implemented by firmware and exercised by driver code.

The implied command flows are resource-lifecycle oriented:

1. Allocate or configure a resource using an MCDI command, receiving an opaque handle where applicable.
2. Use the returned handle in follow-up commands to set detailed state, query state, stream data, or proxy actions to another client.
3. Free or tear down the resource through the matching command.

Important visible sequences include vswitch/vport/vadaptor setup before EVB assignment, RSS context allocation before key/table/flags setup, VirtIO feature query/test before queue init, queue fini returning indices for migration into a later init, MAE capability discovery before allocating counters/encap headers/MAC IDs/action sets, and MAE counter stream start/credit/stop sequencing. `MC_CMD_KR_TUNE` is an operation-dispatch command: its first byte selects a suboperation whose typed request/response layout is also defined in this chunk.

## State And Data Effects

The macros themselves do not mutate local program state. They define protocol contracts for firmware-managed state:

- EVB/vswitch/vport/vadaptor state: upstream ports, v-switch type, VLAN tag policy, MAC lists, vAdaptor MAC/VLAN behavior, and PF/VF EVB port assignment.
- RSS state: context allocation, context type, queue span, indirection table storage, Toeplitz key, indirection table contents, and hash mode flags.
- Diagnostic state: explicit or unsolicited dumps can move data between NVRAM, host memory, host-memory MLI structures, or UART; offline BIST tears down queues and quiesces the chip.
- Function/privilege state: PF/VF identity, link-state mode, privilege masks, client handles, dynamic-client family ownership, VI user assignment, and permanent client MAC-address hints.
- Parser/tunnel/timer state: parser-dispatcher options, tunnel UDP port mappings, resets caused by tunnel configuration, EVQ timer modes and rounded actual timer durations.
- VirtIO state: device feature sets, per-queue negotiated feature bits, queue memory addresses, queue indices, PASID, MSI-X vector, target VF, m-port selection, and doorbell BAR offsets.
- MAE state: field-support capabilities, match-key structures, m-port selectors, endpoint selectors, counter IDs/lists/generation counts, streamed counter packet credits, encap header IDs, MAC address IDs, and action-set configuration.

Many identifiers are explicitly opaque or have reserved invalid values, such as RSS context `0xffffffff`, `CLIENT_HANDLE_NULL`, `MAE_MPORT_SELECTOR_NULL`, MAE counter/encap/MAC null IDs, PF/VF null values, and do-not-change sentinel values.

## Dependencies

- All command definitions depend on the broader MCDI wire-format conventions used throughout `mcdi_pcol.h`: `_IN` and `_OUT` buffers, byte offsets, field lengths, low-bit numbers, widths, `LENMIN`/`LENMAX`/`LENMAX_MCDI2`, and variable-array count macros.
- Privilege bindings depend on `SRIOV_CTG_*` categories defined elsewhere in the header or generated protocol set: `GENERAL`, `ONLOAD`, `ADMIN`, `INSECURE`, `ADMIN_TSA_UNBOUND`, `ALLOC_CLIENT`, and `MAE`.
- Several comments reference enums or structures outside this range: `PCIE_INTERFACE`, `RSS_MODE`, `DESC_ADDR_REGION`, `LICENSED_APP_ID_xxx`, `NVRAM_PARTITION_TYPE_LICENSE`, `MC_CMD_WORKAROUND`, `MAE_COUNTER_TYPE`, `MAE_COUNTER_ID`, `MAE_MPORT_END`, `MAE_FIELD_UNSUPPORTED`, `MAE_COUNTERS_PACKETISER_STREAM_START`, and capability bits from `MC_CMD_GET_CAPABILITIES`/`MC_CMD_GET_CAPABILITIES_V7`/`V9`.
- MAE action-set fields depend on resources allocated by other MAE commands: encap header IDs, counter IDs or counter-list IDs, MAC IDs, and m-port selectors.
- VirtIO queue setup depends on the VirtIO 1.1 feature-bit format, host DMA address validity, function-local VI instances, and optional PF-to-child-VF targeting.
- Descriptor-address region APIs depend on function address-space mode returned by `MC_CMD_GET_DESC_ADDR_INFO`; region operations are only valid for regioned mappings.
- Consumers must use the matching MCDI packing/unpacking helpers from the SFC driver tree. The numeric offsets and lengths are the API; macro names are also part of the compile-time contract for generated or token-pasting code.

## Risks And Invariants

- Numeric fidelity is critical. A wrong offset, length, bit position, enum value, or array-length formula silently changes the firmware wire format.
- Variable-length responses and MCDI2 maxima must be handled carefully. Several arrays have different MCDI1 and MCDI2 capacities, and count macros derive element counts from response lengths.
- Capability negotiation is required for newer fields. RSS `_MODE` flags require `ADDITIONAL_RSS_MODES`; MAE action-set V2 requires `MAE_ACTION_SET_ALLOC_V2_SUPPORTED`; MAE V2/V3 capability responses must be detected by response length; RSS allocation V2 and MAE counter-type features also depend on capabilities.
- Security boundaries are explicit but easy to misuse. Dump commands are `SRIOV_CTG_INSECURE`; offline BIST is `ADMIN_TSA_UNBOUND`; MAE commands are `SRIOV_CTG_MAE`; dynamic client allocation requires `GRP_ALLOC_CLIENT`; arbitrary DMA privileges exist in `MC_CMD_PRIVILEGE_MASK`.
- Some commands intentionally cause disruptive state changes: vPort reconfiguration can reset the v-port user function, tunnel UDP-port updates can reset all functions, offline BIST tears down queues and requires reboot, and scheduler-credit checks are meaningful only on idle NICs.
- Opaque handle semantics must be preserved. Drivers should not infer structure from RSS context IDs, client handles, MAE IDs, or m-port IDs beyond documented sentinel values.
- Endianness is part of the ABI. MAE match/action fields named `*_BE` and MAC addresses in network order must not be treated as native-endian integers.
- Free operations may return partial results. MAE counter, encap-header, and MAC free commands report IDs actually freed and include comments that invalid driver behavior can stop freeing at a failing entry.
- Some comments preserve deprecated or obsolete aliases for compatibility. Removing or renaming them can break existing consumers even if newer names exist.
- The range ends mid-structure, so local validation cannot prove `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN_LEN` coverage or all V2 fields.

## Unresolved Cross-Chunk References

- Lines before 19484 contain the start of the surrounding MCDI message-type section and the include context for this generated header.
- `MC_CMD_RSS_CONTEXT_SET_FLAGS` and `GET_FLAGS` refer to `RSS_MODE` and `ADDITIONAL_RSS_MODES`, defined outside this slice.
- `MC_CMD_GET_DESC_ADDR_REGIONS` returns `DESC_ADDR_REGION` structures, but that structure is not visible here.
- `MC_CMD_GET_WORKAROUNDS` says its enum bits must correspond with `MC_CMD_WORKAROUND`, whose command definition is outside this range.
- `PCIE_INTERFACE`, `PCIE_INTERFACE_CALLER`, `MAE_MPORT_END`, `MAE_COUNTER_TYPE`, `MAE_COUNTER_ID`, and `MAE_FIELD_UNSUPPORTED` are referenced but not fully defined in this chunk.
- The MAE field-pair structures are visible, but commands that consume them for action-rule and outer-rule insertion are not in this line range.
- `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN` begins at line 24478 and is incomplete at line 24509; later lines define the remaining V2 flags/fields and the action-set allocation response.
- The closing parts of the header, later MAE APIs, and all C call sites that pack and send these MCDI commands are outside this chunk.
