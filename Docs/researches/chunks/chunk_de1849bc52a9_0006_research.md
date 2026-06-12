# Chunk Research: chunk_de1849bc52a9_0006

Source path: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`
Line range: 24510-25920

## Scope

This chunk is the tail of a generated MCDI protocol C header. It contains no executable functions; its API surface is a set of preprocessor constants that define firmware command IDs, privilege categories, request/response lengths, field offsets, field sizes, bit positions, enum values, and variable-array sizing helpers. Consumers use these macros to pack and unpack MCDI messages for the Solarflare/Xilinx EF100 MAE, generic table API, and X4 low-latency queue management.

The chunk starts in the middle of `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN`, defines the full `MC_CMD_MAE_ACTION_SET_ALLOC_V3_IN` variant and its shared output, then covers action set/list free/allocation, outer/action rule insertion and deletion, m-port lookup/allocation/journaling, generic table descriptors and mutations, queue handle layout, low-latency queue allocation/free, and finally closes `MCDI_PCOL_H`.

## APIs And Data Contracts

### MAE action set allocation variants

The beginning of the chunk completes `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN` by defining action flags and payload fields for VLAN push/pop, decapsulation, marking, NAT, TTL decrement, reported source m-port, RDP route replacement, LACP plugin fields, VLAN insertion fields, encapsulation header ID, delivery m-port selector, counter list or single counter ID, mark value, source/destination MAC IDs, DSCP control, and ECN control.

`MC_CMD_MAE_ACTION_SET_ALLOC_V3_IN` is advertised as conditional on `MAE_ACTION_SET_ALLOC_V3_SUPPORTED` in `MC_CMD_GET_CAPABILITIES_V10_OUT`. It mostly mirrors V2 and extends the layout to 53 bytes with:

- `RDP_OVERWRITE` at byte 51, containing `RDP_C_PL`, `RDP_D_PL`, `RDP_PL_CHAN`, and `RDP_OUT_HOST_CHAN` bits.
- `NET_CHAN` at byte 52, an outgoing `CH_VC` override for `DO_SET_NET_CHAN`, explicitly not usable with `DO_SET_SRC_MPORT`.

Both V2 and V3 depend on null/sentinel IDs from earlier chunks: `ENCAP_HEADER_ID_NULL`, `MPORT_SELECTOR_NULL`, `MAE_COUNTER_ID_NULL`, and `MAC_ID_NULL`. The single-counter fast path is valid only for counters allocated with `COUNTER_TYPE=AR`, and `COUNTER_LIST_ID` and `COUNTER_ID` are mutually exclusive.

The shared `MC_CMD_MAE_ACTION_SET_ALLOC_OUT` returns a 32-bit `AS_ID`; the high bit is guaranteed clear for real action-set IDs so clients can distinguish them from action-set-list IDs. `ACTION_SET_ID_NULL` is `0xffffffff`.

### MAE action set/list lifetime

`MC_CMD_MAE_ACTION_SET_FREE` (`0x14e`, `SRIOV_CTG_MAE`) frees one or more action-set IDs. Its request and response are variable arrays of up to 32 IDs in MCDI1/MCDI2, and comments say it has the same semantics as `MC_CMD_MAE_COUNTER_FREE`.

`MC_CMD_MAE_ACTION_SET_LIST_ALLOC` (`0x14f`, `SRIOV_CTG_MAE`) creates an action set list. The request carries a count and a variable array of action-set IDs. The final element may itself be a previously allocated ASL, creating a sublist/superlist composition to reduce resource usage. The response returns `ASL_ID`; the high bit is guaranteed set for real ASL IDs, distinguishing ASLs from action sets. `ACTION_SET_LIST_ID_NULL` is `0xffffffff`.

`MC_CMD_MAE_ACTION_SET_LIST_FREE` (`0x150`, `SRIOV_CTG_MAE`) frees one or more ASL IDs with the same variable-array/free semantics as counters.

### MAE outer rule and action rule programming

`MC_CMD_MAE_OUTER_RULE_INSERT` (`0x15a`, `SRIOV_CTG_MAE`) inserts encapsulation parsing rules and may influence lookup sequence. The request includes:

- `ENCAP_TYPE`, using `MAE_MCDI_ENCAP_TYPE`.
- `PRIO`, where lower values are higher priority and must be less than `MC_CMD_MAE_GET_CAPS_OUT.ENCAP_PRIOS`.
- `ACTION_CONTROL`/deprecated `LOOKUP_CONTROL`, with `DO_CT`, `CT_VNI_MODE`, `DO_COUNT`, `CT_TCP_FLAGS_INHIBIT`, `RECIRC_ID`, and `CT_DOMAIN` subfields.
- `COUNTER_ID`, used only with `DO_COUNT` and required to be an OR counter.
- Variable `FIELD_MATCH_CRITERIA` bytes in `MAE_ENC_FIELD_PAIRS` format.

The output returns an outer rule ID, with `OUTER_RULE_ID_NULL` as `0xffffffff`. `MC_CMD_MAE_OUTER_RULE_REMOVE` (`0x15b`) removes one or more outer rule IDs using the same batched free semantics.

`MAE_ACTION_RULE_RESPONSE` is a 16-byte structure used by action rule insert/update commands. It selects either an `ASL_ID` or an `AS_ID` (only one may be non-null), plus lookup control bits. It is an error to set both `DO_CT` and `DO_RECIRC`. If either lookup redirection flag is set, `COUNTER_ID` must name an AR counter; otherwise it must be null.

`MC_CMD_MAE_ACTION_RULE_INSERT` (`0x15c`, `SRIOV_CTG_MAE`) inserts an action rule with priority, response structure, zeroed reserved dword, and variable `MAE_FIELD_MASK_VALUE_PAIRS` match criteria. The comment ties valid masks to `MC_CMD_MAE_GET_MATCH_FIELD_CAPABILITIES`. The output returns an action rule ID, with `ACTION_RULE_ID_NULL` as `0xffffffff`.

`MC_CMD_MAE_ACTION_RULE_UPDATE` (`0x15d`) atomically changes an existing rule response. Firmware may return `ENOTSUP`; the driver fallback is delete and insert. `MC_CMD_MAE_ACTION_RULE_DELETE` (`0x155`) deletes one or more action rule IDs and returns deleted IDs.

### MAE m-port commands and descriptors

`MC_CMD_MAE_MPORT_LOOKUP` (`0x160`, `SRIOV_CTG_GENERAL`) maps a 32-bit m-port selector to a concrete m-port ID.

`MC_CMD_MAE_MPORT_ALLOC` (`0x163`, `SRIOV_CTG_MAE`) allocates m-ports for action-rule matching or delivery. The base, alias, and VNIC request variants all carry a type and a 128-bit UUID. The visible type enum values are:

- `MPORT_TYPE_ALIAS`: traffic can be sent using an override descriptor; received traffic goes to a nominated VNIC and carries alias metadata.
- `MPORT_TYPE_VNIC`: has a VNIC attached and can be used as an m-port selector during queue creation.

The alias variant also takes `DELIVER_MPORT`, which currently must be `MAE_MPORT_SELECTOR_ASSIGNED`. The alias response returns both `MPORT_ID` and a unique label used in packet metadata for traffic delivered through the alias.

`MC_CMD_MAE_MPORT_FREE` frees a previously allocated m-port ID.

`MAE_MPORT_DESC` is a 52-byte descriptor for m-port journal output. It includes:

- identity and common flags: `MPORT_ID`, `FLAGS`, and caller-visible `CAN_RECEIVE_ON`, `CAN_DELIVER_TO`, `CAN_DELETE`, `IS_ZOMBIE`.
- `MPORT_TYPE`: net port, alias, or VNIC.
- a 128-bit UUID and reserved common space.
- type-specific union-like fields at shared offsets: net port index, alias delivery m-port ID, VNIC client type, function interface, PF/VF index, and plugin reserved field.

`MC_CMD_MAE_MPORT_READ_JOURNAL` (`0x147`, `SRIOV_CTG_MAE`) drains a per-client firmware journal of m-port creations/deletions. The journal is clear-on-read and regenerated after FLR or `MC_CMD_ENTITY_RESET`. The response carries `MORE`, descriptor count, `SIZEOF_MPORT_DESC`, and a variable descriptor byte array. Drivers must stride by `SIZEOF_MPORT_DESC` because the descriptor may grow.

### Generic table API

`TABLE_FIELD_DESCR` is an 8-byte structure describing one field within a wide key/mask/response value. It names a `TABLE_FIELD_ID`, bit offset (`LBN`), bit width, mask type, and scheme version. Mask types include never selected, exact, ternary, whole-field, and longest-prefix-match.

`MC_CMD_TABLE_LIST` (`0x1c9`, `SRIOV_CTG_GENERAL`) pages through accessible `TABLE_ID` values. The request supplies the first table index; the response returns total table count and as many table IDs as fit.

`MC_CMD_TABLE_DESCRIPTOR` (`0x1ca`, `SRIOV_CTG_GENERAL`) returns table capacity, type, key/response widths, key/response field counts, priority and mask capacities, allocation flags, scheme version, and a paged array of `TABLE_FIELD_DESCR` structures. Table types are direct, BCAM, TCAM, and STCAM. If `ALLOC_MASKS` is set, STCAM entries use an allocated `MASK_ID` instead of inline mask data.

`MC_CMD_TABLE_INSERT` (`0x1cd`, `SRIOV_CTG_GENERAL`) inserts a new table entry. The request specifies table ID, key width, mask width or mask ID, response width or priority, reserved padding, and packed 32-bit words containing key, optional mask, and optional response. The packed data is little-word ordered: bits `[31:0]`, then `[63:32]`, and so on, padded at the most significant end to a 32-bit multiple. Errors include unknown table or bad parameters, existing entry, no space, or lack of permission; extended MCDI error arguments may expose raw CAM errors.

`MC_CMD_TABLE_DELETE` (`0x1cf`, `SRIOV_CTG_GENERAL`) shares the same request packing shape but deletes an existing entry. Response length is zero. The comments still mention response data generically, but for delete operations response width must be zero.

### Queue handle and low-latency queues

`MC_CMD_QUEUE_HANDLE` is a 32-bit structure used on X4 to identify both queue number and queue type in MCDI calls. Low 24 bits are the queue number; high 8 bits are queue type. Queue type enum values distinguish full-featured VI, low-latency TXQ, RXQ, and EVQ. The comments warn that the type bits must be masked off when indexing a queue in the BAR.

`MC_CMD_ALLOC_LL_QUEUES` (`0x1dd`, `SRIOV_CTG_GENERAL`) allocates low-latency X3-style queues for the current PCI function. The request supplies min/max acceptable counts for TXQs, RXQs, and EVQs. The response reports allocated counts and a variable list of `MC_CMD_QUEUE_HANDLE` values, ordered TXQs then RXQs then EVQs, not necessarily contiguous.

`MC_CMD_FREE_LL_QUEUES` (`0x1de`, `SRIOV_CTG_GENERAL`) frees a counted variable list of queue handles. Handles must previously have been allocated by `MC_CMD_ALLOC_LL_QUEUES`, and the type bits are expected to identify each queue class.

## Control Flow And Protocol Sequencing

The chunk encodes expected driver/firmware sequencing rather than C control flow:

1. Allocate prerequisite resources such as counters, MAC IDs, encap headers, and m-ports in earlier/later MAE command families.
2. Allocate one or more action sets with V2 or V3 input layouts depending on capability advertisement. Choose null sentinel IDs to disable optional actions.
3. Optionally compose action sets into ASLs. ASL IDs are deliberately high-bit distinguished from AS IDs.
4. Insert outer rules for encapsulated traffic parsing and lookup behavior.
5. Insert action rules whose response points to exactly one action set or action set list and may request CT or recirculation, but not both.
6. Update action rule responses atomically if supported; otherwise delete/insert.
7. Delete rules and free AS/ASL/m-port resources using the batched free commands.
8. Use m-port journal reads to synchronize per-client m-port state after creations, deletions, FLR, or entity reset.
9. For the generic table API, list tables, page descriptors, pack key/mask/response data according to descriptors, then insert/delete entries.
10. For low-latency queues, allocate queues by requested min/max class counts, use typed handles in MCDI calls, mask type bits for BAR indexing, and free handles explicitly.

## State And Resource Ownership

Firmware owns all stateful objects described here. Driver-visible state consists of IDs and descriptors returned by MCDI calls:

- Action set IDs, action set list IDs, outer rule IDs, action rule IDs, m-port IDs, m-port alias labels, table IDs/field descriptors, and queue handles.
- Batched free/delete commands return the subset of IDs successfully freed/deleted, mirroring `MC_CMD_MAE_COUNTER_FREE` semantics from outside this chunk.
- The m-port journal is per-client, clear-on-read state. Its `MORE` flag and descriptor count require repeated reads until drained.
- Table descriptors and `SCHEME` fields version the table programming contract; clients that do not understand a scheme are instructed to treat the table as unprogrammable.
- Low-latency queue handles encode both identity and class in a single value; the same value is passed back to firmware but only the number bits are meaningful for BAR queue indexing.

## Dependencies

Visible references to definitions outside this chunk include:

- Capability and error definitions: `MC_CMD_GET_CAPABILITIES_V10_OUT`, `MAE_ACTION_SET_ALLOC_V3_SUPPORTED`, `MC_CMD_MAE_GET_CAPS_OUT.ENCAP_PRIOS`, `MC_CMD_ERR_ENOSPC`, `ENOTSUP`, `EINVAL`, `EEXIST`, `ENOENT`, `EPERM`, and MCDI extended error argument handling.
- MAE enums and sentinels: `MAE_COUNTER_ID`, `MAE_COUNTER_TYPE=AR/OR`, `MAE_MCDI_ENCAP_TYPE`, `MAE_CT_VNI_MODE`, `MAE_MPORT_SELECTOR_ASSIGNED`, `ENCAP_HEADER_ID_NULL`, `MPORT_SELECTOR_NULL`, `MAE_COUNTER_ID_NULL`, and `MAC_ID_NULL`.
- Packed criteria structures: `MAE_ENC_FIELD_PAIRS`, `MAE_FIELD_MASK_VALUE_PAIRS`, `TABLE_ID`, and `TABLE_FIELD_ID`.
- Privilege categories: `SRIOV_CTG_MAE` and `SRIOV_CTG_GENERAL`.
- Reset and queue consumers outside the chunk: `MC_CMD_ENTITY_RESET`, queue creation commands that accept m-port selectors or `MC_CMD_QUEUE_HANDLE`, and driver code that uses BAR queue indices.

## Risks And Edge Cases

- The chunk begins mid-definition of `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN`; earlier V2 length, leading flags, and command context must be read from the previous chunk before generating a complete V2 packer.
- V3 action-set allocation is capability-gated. Sending V3 layouts without checking `MAE_ACTION_SET_ALLOC_V3_SUPPORTED` risks firmware rejection or misinterpretation.
- Several fields have explicit mutual exclusions: `COUNTER_LIST_ID` vs `COUNTER_ID`, `DO_SET_NET_CHAN` vs `DO_SET_SRC_MPORT`, `ASL_ID` vs `AS_ID`, and `DO_CT` vs `DO_RECIRC`.
- Variable array length macros must be applied carefully. Some request lengths count bytes (`1*(num)`) while others count 32-bit words (`4*(num)`) or 8-byte descriptors.
- Many free/delete commands batch IDs and return the IDs actually processed. Callers must not assume all requested IDs were freed unless response parsing confirms it.
- `MC_CMD_MAE_MPORT_READ_JOURNAL` is destructive/clear-on-read. Lost or ignored output can desynchronize the driver from firmware m-port state until a reset or explicit rebuild.
- `MAE_MPORT_DESC` overlays type-specific fields at common offsets. Consumers must branch on `MPORT_TYPE`/VNIC client type before interpreting the union-like region.
- Table insert/delete packing is descriptor-driven. Wrong widths, mask representation, word order, or padding can program different match keys than intended.
- `MC_CMD_TABLE_DESCRIPTOR_OUT_SCHEME` and `TABLE_FIELD_DESCR_SCHEME` are forward-compatibility gates. Assuming scheme 0 semantics for future schemes would be unsafe.
- Queue handles include type bits. Using the raw 32-bit handle as a BAR index without masking can access the wrong queue address.
- The final `#endif` closes the whole header, so any merge or generation error before this chunk can affect include-guard correctness for all consumers.

## Unresolved Cross-Chunk References

- The complete start of `MC_CMD_MAE_ACTION_SET_ALLOC`, including base and V2 command lengths, command ID, and any earlier flags, is in the preceding chunk.
- Definitions for `MAE_FIELD`, `MAE_MCDI_ENCAP_TYPE`, `MAE_CT_VNI_MODE`, `MAE_COUNTER_ID`, `TABLE_ID`, and `TABLE_FIELD_ID` are earlier in the file.
- The semantics of `MC_CMD_MAE_COUNTER_FREE`, repeatedly referenced by free/delete commands, are outside this chunk.
- Match-pair structure layouts (`MAE_ENC_FIELD_PAIRS`, `MAE_FIELD_MASK_VALUE_PAIRS`) are not defined here, so exact parsing of rule criteria requires earlier chunks.
- Capability discovery commands (`MC_CMD_GET_CAPABILITIES_V10_OUT`, `MC_CMD_MAE_GET_CAPS_OUT`, and `MC_CMD_MAE_GET_MATCH_FIELD_CAPABILITIES`) are referenced but not defined in this range.
- Queue creation/use commands that consume `MC_CMD_QUEUE_HANDLE` and m-port selectors are not visible in this chunk.
- The chunk ends at the file footer; there is no following source chunk for this file, but merged research must account for all prior chunks before describing whole-file coverage.
