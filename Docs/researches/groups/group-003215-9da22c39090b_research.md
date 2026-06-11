## `sources/bpf-next/drivers/scsi/isci/remote_node_context.c`
- Purpose: implements the `sci_remote_node_context` lifecycle/state machine that mirrors SCU remote-node context (RNC) state in software and drives post/invalidate/resume/suspend commands to hardware.
- Important symbols: `sci_remote_node_context_construct_buffer()` fills `union scu_remote_node_context`; `sci_remote_node_context_event_handler()` handles SCU RNC events; `sci_remote_node_context_suspend()/resume()/destruct()` are the public transition APIs; `sci_remote_node_context_state_table` wires entry/exit hooks for `SCI_RNC_*` states.
- Configuration/data dependencies: pulls addressing and timeout policy from `isci_host->user_parameters`, target properties from `domain_device`, port/controller linkage from `isci_remote_device`, and SCU opcodes/events from `scu_task_context.h` and `scu_event_codes.h`.
- Integration role: this is the gate between device state and request execution. `request.c` asks it to suspend on error completions and resumes it before task starts; it also posts transport setup for direct-attached devices and wakes `ihost->eventq` for observers/abort paths.
- Risks: many transitions rely on asynchronous hardware events and `destination_state` side effects; ordering is only partly guarded with `smp_wmb()` plus waitqueue wakeups. `sci_rnc_by_id()` can return `NULL`, but buffer constructors/validators assume success. Suspend/resume behavior differs for direct SATA vs expander-attached SATA, so wrong device classification would break TCi/NCQ mapping cleanup.
- Study notes: track `destination_state` carefully; it encodes deferred intent across transient states. `SCI_RNC_AWAIT_SUSPENSION` is a software wait for later hardware suspend events, while `SCI_RNC_TX_*_SUSPENDED` are hardware-confirmed states.

## `sources/bpf-next/drivers/scsi/isci/remote_node_context.h`
- Purpose: declares the software RNC object, its states, suspend reasons, callbacks, and public API.
- Important symbols/configuration: `SCIC_SDS_REMOTE_NODE_CONTEXT_INVALID_INDEX` marks unusable RNIs; `enum scis_sds_remote_node_context_states` comes from the `RNC_STATES` macro list; `enum sci_remote_node_context_destination_state` is central for deferred transitions; `SCI_SOFTWARE_SUSPEND_CMD` and `SCI_SOFTWARE_SUSPEND_EXPECTED_EVENT` bind software suspend policy to SCU opcodes/events.
- Dependencies: includes `isci.h` for base types and `struct sci_base_state_machine`; forward-declares request/device types so callers do not need full definitions.
- Integration role: exposes the RNC contract used by remote-device and request logic, especially `is_ready`, `is_suspended`, `resume`, `suspend`, and `is_safe_to_abort`.
- Risks: `sci_remote_node_context_is_being_destroyed()` treats both explicit final-destination and already-initial state as “being destroyed”; callers must understand that this conflates “not yet created” and “destroyed”. Macro-generated enums/string tables require strict ordering consistency with the `.c` implementation.
- Study notes: the header comments describe intended semantics of each `SCI_RNC_*` state and are useful for mapping code paths in the `.c` state table.

## `sources/bpf-next/drivers/scsi/isci/remote_node_table.c`
- Purpose: manages allocation/release of SCU remote-node indices, including grouped allocation for STP devices that need three consecutive entries.
- Important symbols: `sci_remote_node_table_initialize()` seeds availability bitmaps; `sci_remote_node_table_allocate_remote_node()` dispatches between single-node and triple-node allocation; release mirrors that with `sci_remote_node_table_release_remote_node_index()`.
- Data structure shape: `available_remote_nodes` stores 3-node groups in 4-bit nibbles; `remote_node_groups[0..2]` are secondary bitmaps indexing groups with 1, 2, or 3 free entries for faster search.
- Dependencies: relies on constants from `remote_node_table.h`, especially `SCU_STP_REMOTE_NODE_COUNT`, `SCU_SSP_REMOTE_NODE_COUNT`, `SCIC_SDS_REMOTE_NODE_TABLE_FULL_SLOT_VALUE`, and sizing macros.
- Integration role: provides the allocator feeding `remote_node_index` values later consumed by `remote_node_context` and request task contexts.
- Risks: arithmetic is compact and easy to misread. `slot_normalized = (...) * sizeof(u32)` is effectively using `4` as a nibble-width constant, which is correct here but semantically opaque. No locking appears in this file, so external serialization is required. `BUG_ON` guards make bad indices fatal.
- Study notes: group-table index `0/1/2` means “slot with 1/2/3 free RNIs,” not protocol type. Single-node allocation degrades from group 0 to 2; triple allocation only uses fully free groups.

## `sources/bpf-next/drivers/scsi/isci/remote_node_table.h`
- Purpose: defines bitmap layout, sizing macros, node-count constants, and the `sci_remote_node_table` container.
- Important symbols/configuration: `SCU_STP_REMOTE_NODE_COUNT == 3`, `SCU_SSP_REMOTE_NODE_COUNT == 1`, `SCU_SATA_REMOTE_NODE_COUNT == 1`; `SCIC_SDS_REMOTE_NODE_SETS_PER_DWORD` and related macros determine array packing; `SCIC_SDS_REMOTE_NODE_TABLE_INVALID_INDEX` and `FULL_SLOT_VALUE` are the main sentinel values.
- Dependencies: includes `isci.h` for `u16/u32` and `SCI_MAX_REMOTE_DEVICES`.
- Integration role: ABI-like layout for the in-driver RNI allocator; consumers depend on the exact packing assumptions used by `remote_node_table.c`.
- Risks: comments and naming mix “bytes,” “DWORDs,” and “groups,” so it is easy to confuse nibble positions with byte offsets. Array sizes are compile-time fixed from `SCI_MAX_REMOTE_DEVICES`, while initialization only marks a runtime subset as valid.
- Study notes: this header is best read together with `remote_node_table.c`; the implementation reveals how the nibble/group abstractions map onto these macros.

## `sources/bpf-next/drivers/scsi/isci/request.c`
- Purpose: implements request construction, protocol-specific task-context population, request state machines, frame/completion/event handlers, abort handling, and libsas completion mapping for SSP/STP/SATA/SMP/TMF work.
- Important symbols: `sci_request_build_sgl()` and `to_sgl_element_pair*_dma()` build SCU SGL chains; `scu_ssp_request_construct_task_context()`, `scu_sata_request_construct_task_context()`, and `sci_io_request_construct_smp()` populate hardware task contexts; `sci_io_request_frame_handler()` and `sci_io_request_tc_completion()` are the main runtime dispatchers; `isci_request_io_request_complete()` translates SCI/SCU outcomes into libsas task status.
- Dependencies: heavy coupling to `request.h`, `scu_task_context.h`, `sas.h`, `scu_completion_codes.h`, `scu_event_codes.h`, Linux DMA/scatterlist APIs, libsas task structures, and remote-device/RNC APIs.
- Integration role: this is the core execution layer between libsas tasks and SCU hardware. It consumes RNC state, emits SCU task contexts and post-context commands, reacts to unsolicited frames and completion codes, and finishes tasks back into the SCSI/SAS stack.
- Protocol coverage: SSP normal I/O and TMF, SMP request/response framing, STP/SATA raw/UDMA/NCQ/PIO, ATAPI packet paths, and DIF insert/strip setup for protected SCSI I/O.
- Risks: large stateful surface with many protocol-specific branches. `req_state_name()` lacks bounds checking. PIO and ATAPI flows reconstruct task contexts mid-flight and depend on unsolicited frame ordering. Early-completion paths synthesize or reinterpret device responses. `isci_request_execute()` returns `ret` initialized to `0` regardless of `status`, which is notable if callers expect SCI error codes from this function.
- Study notes: follow the lifecycle in order: `isci_*_request_build()` -> `sci_request_start()` -> state-specific frame/TC handlers -> `SCI_REQ_COMPLETED` enter hook -> `isci_request_io_request_complete()`. Also note the cross-file link where `sci_request_handle_suspending_completions()` converts selected SCU completion codes into RNC suspend requests.

## `sources/bpf-next/drivers/scsi/isci/request.h`
- Purpose: defines the request object, STP/PIO helper state, request-state enum, and public request-management APIs.
- Important symbols: `struct isci_request` embeds protocol payload buffers, a hardware task-context pointer, inline SGL storage, completion/status fields, and state flags such as `IREQ_PENDING_ABORT`, `IREQ_ABORT_PATH_ACTIVE`, and `IREQ_NO_AUTO_FREE_TAG`; `REQUEST_STATES` enumerates the request state machine.
- Dependencies: includes `isci.h`, `host.h`, and `scu_task_context.h`; uses libsas task and TMF types through the tagged union.
- Integration role: shared contract between request execution logic and the rest of the driver. The memory layout matters because `sci_io_request_get_dma_addr()` computes device DMA addresses by offsetting within the `isci_request` object.
- Risks: `sci_io_request_get_dma_addr()` assumes the requested subobject lives entirely inside `struct isci_request`; layout changes can silently break DMA-address derivation. `saved_rx_frame_index` comment says “non-NULL,” but the field is an integer index with `SCU_INVALID_FRAME_INDEX` sentinel semantics.
- Study notes: the inline SGL scheme is split between the first two pairs living inside `struct scu_task_context` and overflow pairs in `sg_table[]`; helper functions in `request.c` abstract that detail.

## `sources/bpf-next/drivers/scsi/isci/sas.h`
- Purpose: local protocol definitions for SATA FIS types, SSP IU wire layouts, selected SMP request payload layouts, and a simple SAS address wrapper.
- Important symbols: FIS constants like `FIS_REGH2D`, `FIS_PIO_SETUP`, `FIS_DATA`; `SSP_RESP_IU_MAX_SIZE`; packed `struct ssp_cmd_iu`, `struct ssp_task_iu`, `struct smp_req`, and specific SMP request bodies.
- Dependencies: only includes `<linux/kernel.h>` here, but the structures are consumed widely by `request.c` and related code paths.
- Integration role: acts as the driver-local wire-format header for building SSP/STP/SMP command and response buffers placed into SCU task contexts or copied from unsolicited frames.
- Risks: comments explicitly note several items belong in `<scsi/sas.h>` instead; duplication with kernel-wide protocol definitions can drift. `struct sci_sas_address` is a custom split-`u32` representation while much of libsas uses byte arrays.
- Study notes: these structures are packed protocol payloads, not higher-level driver state. Endianness handling is mostly done in callers with `sci_swab32_cpy()` and explicit field writes.

## `sources/bpf-next/drivers/scsi/isci/scu_completion_codes.h`
- Purpose: defines SCU completion-code bitfields, extraction/normalization macros, and normalized transport-layer completion constants.
- Important symbols/configuration: `SCU_GET_COMPLETION_TYPE/STATUS/TL_STATUS/INDEX/FRAME_INDEX`, `SCU_MAKE_COMPLETION_STATUS()`, and `SCU_NORMALIZE_COMPLETION_STATUS()` are the main decode helpers used by request logic.
- Integration role: `request.c` uses these macros pervasively to classify good completions, early responses, transport errors, open rejects, and unsolicited-frame indices.
- Risks: this file behaves like hardware ABI. Macro correctness and exact shifts/masks are critical. Two constants use `((U32)...)` instead of `((u32)...)`, which is suspicious and may depend on an external typedef/macro not visible here. Several symbolic names intentionally alias the same numeric code, so readers must interpret them by protocol context.
- Study notes: normalized constants are pre-shift values; comparisons against raw completion words usually go through `SCU_MAKE_COMPLETION_STATUS(...)` or `SCU_GET_COMPLETION_TL_STATUS(...)`.

## `sources/bpf-next/drivers/scsi/isci/scu_event_codes.h`
- Purpose: defines SCU event-code layout, composition/extraction macros, and named event constants for transport, RNC, broadcast, SMU, and scheduler events.
- Important symbols: `scu_get_event_type()`, `scu_get_event_specifier()`, `scu_get_event_code()`; `SCU_EVENT_TL_RNC_SUSPEND_TX`, `SCU_EVENT_TL_RNC_SUSPEND_TX_RX`, `SCU_EVENT_POST_RNC_COMPLETE`, `SCU_EVENT_POST_RNC_INVALIDATE_COMPLETE`, and `SCU_EVENT_POST_RCN_RELEASE` are especially important for RNC state handling.
- Dependencies: uses `u32`-sized bit encodings consistent with the completion/event path in the rest of the driver.
- Integration role: `remote_node_context.c` keys state transitions off these event values; `request.c` also inspects event specifiers for PIO error handling.
- Risks: event names distinguish type-only and full type+specifier matches; callers must choose the right macro. The `SCU_EVENT_POST_RCN_RELEASE` spelling uses `RCN` rather than `RNC`, so code readers need to follow the exact symbol rather than assume consistent naming.
- Study notes: type masks occupy bits 24..27 and specifiers bits 18..23; helpers intentionally preserve those positions instead of always normalizing to small integers.

## `sources/bpf-next/drivers/scsi/isci/scu_remote_node_context.h`
- Purpose: declares the hardware SRAM layout for SCU remote-node contexts.
- Important symbols: `struct ssp_remote_node_context` defines the bitfield-packed layout actually populated by `remote_node_context.c`; `struct stp_remote_node_context` is currently a placeholder; `union scu_remote_node_context` selects between them.
- Dependencies: consumed directly by `remote_node_context.c` when zeroing, filling, validating, and invalidating host-owned RNC tables.
- Integration role: this is effectively a hardware ABI definition; the software RNC object writes into arrays of this union before issuing SCU POST_RNC commands.
- Risks: extensive bitfields make compiler layout assumptions important. The code currently writes only the `ssp` view even for SATA cases, matching comments that STP target support is not implemented here. Any packing mismatch would corrupt hardware programming.
- Study notes: compare the comments in this file to `sci_remote_node_context_construct_buffer()` to see which fields the driver actively programs versus leaves zeroed.

## `sources/bpf-next/drivers/scsi/isci/scu_task_context.h`
- Purpose: defines the full SCU task-context layout, protocol-specific subcontexts, SGL element formats, command-encoding macros, and several protocol/task-type constants.
- Important symbols/configuration: `SCU_CONTEXT_COMMAND_*` macros encode POST/DUMP TC/RNC operations; `SCU_TASK_CONTEXT_PROTOCOL_*`, `SCU_TASK_PRIORITY_*`, and `scu_ssp_task_type`/`scu_sata_task_type` drive task-context construction; `struct scu_task_context` is the main hardware descriptor written by `request.c`.
- Dependencies: standalone hardware-definition header, but it is central to both request and remote-node code. `request.h` also embeds `struct scu_sgl_element_pair` arrays defined here.
- Integration role: hardware-facing ABI for all I/O submission. `request.c` fills protocol-independent header fields, protocol union members, IU DMA pointers, SGLs, DIF settings, and post-context command words based on these definitions.
- Risks: packed struct plus bitfields means ABI sensitivity to compiler behavior and endianness assumptions. Comments label many fields “must be set to 0” or “read only”; misuse could trigger hardware faults. The command-encoding helpers are easy to misapply because “type,” “subtype,” and “fulltype” overlap.
- Study notes: the layout is organized by hardware offsets; reading it alongside the constructors in `request.c` is the fastest way to learn which fields matter for SSP, STP/SATA, SMP, and DIF-protected I/O.
