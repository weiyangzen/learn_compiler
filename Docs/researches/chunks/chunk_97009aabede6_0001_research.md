# Chunk Research: chunk_97009aabede6_0001

Source path: `sources/linux/drivers/infiniband/hw/bng_re/bng_roce_hsi.h`
Line range: 1-5907

## Scope

This chunk is the opening and largest visible portion of the generated Broadcom NetXtreme-G RoCE hardware/software interface header. It starts the `_BNG_RE_HSI_H_` include guard, includes `<linux/bnge/hsi.h>`, and defines little-endian wire records, opcodes, flags, masks, shifts, and status values used by the BNG RoCE driver to communicate with firmware and hardware rings.

The range is data-only C ABI content. It contains no executable functions, but it defines the protocol layouts that later code casts onto DMA command queues, completion/event queues, send/receive work queues, and completion queues. The chunk ends mid-definition of `struct cq_res_raweth_qp1_v2`; the rest of that CQE layout and later notification/queue/table records are outside this range.

## APIs And Data Defined

- Include/API boundary:
  - Header guard `_BNG_RE_HSI_H_`.
  - Dependency on `<linux/bnge/hsi.h>` for common kernel/Broadcom HSI types and base definitions.
  - All structs use fixed-size C integer types and many `__le16`, `__le32`, and `__le64` members, making them host-visible representations of little-endian firmware/hardware records.
- Doorbell records:
  - `struct tx_doorbell`, `rx_doorbell`, `cmpl_doorbell`, and `status_doorbell` define 32-bit doorbell payloads with low index fields and high key values.
  - Completion doorbells also define `IDX_VALID` and `MASK` bits.
- Command queue and CREQ base records:
  - `struct cmdq_init` describes command queue PBL, queue level/size, CREQ ring id, and producer index.
  - `struct cmdq_base` defines the common command header fields `opcode`, `cmd_size`, `flags`, `cookie`, `resp_size`, and `resp_addr`.
  - `CMDQ_BASE_OPCODE_*` enumerates firmware commands from QP/SRQ/CQ/MR/GID management through firmware initialization, function query/resource setup, congestion-control, statistics, link aggregation, PNO/path features, mirror config, and RoCE config.
  - `struct creq_base` defines the common completion/event record shape with `type`, valid bit `v`, and `event`.
- Firmware and function commands:
  - `cmdq_query_version` / `creq_query_version_resp` expose firmware and HSI interface version fields.
  - `cmdq_initialize_fw` is the main bring-up ABI. It carries page-table levels and page sizes for QPC, MRW, SRQ, CQ, TQM, TIM, DBR, page-directory DMA addresses, resource counts, per-VF limits, statistics context, and driver version/build fields.
  - `cmdq_deinitialize_fw`, `cmdq_query_func`, `cmdq_set_func_resources`, `cmdq_read_context`, and `cmdq_map_tc_to_cos` define shutdown, capability discovery, resource sizing, context readback, and traffic-class-to-CoS programming.
  - `creq_query_func_resp_sb` is the major capability sideband block. It reports maximum resources, SGE/inline limits, TQM allocation requirements, capability flags for CC generations, optimized transmit, CQE v2, HW retransmission, link aggregation, fixed/variable WQEs, DCN, page-size support, CQ coalescing, memory-region read-only support, modify-QP rate limit support, destroy-context sideband support, mirror/ICRC features, PNO feature flags, EROCE DSCP defaults, max MPR/path/plane values, and rate-limit bounds.
- QP, SRQ, CQ, MR/MW, GID, QP1, and AH command families:
  - QP create/destroy/modify/query records define QP type values for RC, UD, raw ethertype, and GSI; SQ/RQ PBL configuration; queue sizes; SGE limits; CQ/SRQ/PD ids; IRRQ/ORRQ/MSN table pointers and sizes; extended stats context ids; scheduler queue ids; UDP source port and rate-limit modification fields; EROCE fields; and state transitions from reset through error.
  - Query-QP responses include both compact CREQ responses and sideband layouts. `query_qp_extend` adds function-id selection, multi-QP paging via `current_index`, and TLV response variants.
  - SRQ commands define PBL level/page size, event queue id, SRQ size/FWO/SGE, DPI, PD, steering tag, and query sideband data.
  - CQ commands define CQ PBL layout, CNQ id, size, FCO, DPI, steering tag, overflow/infinite/coalescing flags, resize parameters, and destroy response arm/event accounting.
  - MR/MW commands define MRW allocation kinds, register/deregister MR, PBL/log2 page sizes, access flags, keys, VA, sizes, read-only/EROCE flags, and bound-window reporting.
  - GID commands define add/delete/modify/query records carrying GID words, source MAC, VLAN/TPID fields, IPID, hardware and host GID indices, and optional stats context ids.
  - QP1 and AH commands define special GSI QP creation/destruction and address-handle destination GID, RoCE version, SGID index, flow label, VLAN, PD, destination MAC, traffic class, and CC enable.
- RoCE statistics and extended stats:
  - `struct roce_stats_ext_ctx` is a 240-byte DMA stats context with TX/RX RoCE packet, byte, ACK, CNP, ECN, retransmit, sequence, RNR, duplicate, and payload-cut counters.
  - Query stats commands support base stats, extended stats, allocated extended stats contexts, and v2 timestamped sideband results.
  - Sideband stats blocks are large arrays of `__le64` counters for errors, active QPs, overflows, packet/byte totals, and DCN/ECN/CNP behavior.
- Congestion-control and link aggregation:
  - Query and modify RoCE CC records define base CC parameters such as enable, TOS/DSCP/ECN, `g`, phase counts, initial current/target rates, VLAN PCP, RTT, CC mode, TCP CP, inactivity threshold, packets/time per phase, and transmit queue.
  - TLV variants add `cmd_discr`, `tlv_flags`, `tlv_type`, `length`, and `total_size` framing. Gen1, Gen2, Gen1-ext, and Gen2-ext TLVs define extensive masks and fields for CNP timing, rate-table parameters, randomization, DCN queue-level threshold/action tables, retransmission CC reset controls, and CR/BW conversion.
  - `cmdq_set_link_aggr_mode_cc` defines aggregation enable, active/member port maps, aggregation mode, and per-port stats contexts.
- RoCE mirror and global config:
  - `cmdq_roce_mirror_cfg` toggles mirror enable.
  - `cmdq_roce_cfg` configures feature bits such as ICRC check disable and force mirror enable, with response field `feat_cfg_cur`.
- Event records:
  - `creq_func_event` enumerates function-level firmware events and hardware block errors, including VF communication and resource exhaustion.
  - `creq_qp_event` provides generic QP-event status and event codes that mirror command opcodes plus asynchronous QP/CQ error notifications.
  - `creq_qp_error_notification` exposes requester and responder slow-path state reasons, QP xid, and SQ/RQ consumer indices.
  - `creq_cq_error_notification` exposes CQ error reasons such as invalid CQ, overflow, and load failures.
- Send queue and receive queue WQEs:
  - `sq_base` enumerates legacy and v3 WQE types for sends, RDMA read/write, atomics, local invalidate, fast-register PMR, bind, raw QP1 send, UD send, and UDP source-port change.
  - Common `sq_sge` is the 16-byte scatter/gather element of address/key/size.
  - PSN/MSN search records (`sq_psn_search`, `sq_psn_search_ext`, `sq_msn_search`, `sq_msn_search_v3`) describe retransmission lookup metadata.
  - Legacy full and header-only SQ WQEs are defined for send, raw QP1 send, RDMA, atomics, local invalidate, fast-register PMR, and bind.
  - v3 SQ WQEs compress many headers around `wqe_type`, common flags, `wqe_size`, `inline_length`, and `opaque`, then add operation-specific payloads for send, raw QP1 send, UD send, RDMA, atomics, local invalidate, fast-register PMR, bind, and UDP source-port change.
  - RQ WQEs define legacy 128-byte receive WQEs with `wr_id` and v3 512-byte receive WQEs with an opaque field and larger data area.
- CQEs:
  - `cq_base` defines common 32-byte CQE framing: three reserved 64-bit slots, `cqe_type_toggle`, `status`, and `opaque`.
  - Request CQEs report SQ consumer index and push/status bits.
  - Response CQEs for RC, UD, UD v2, UD CFA, UD CFA v2, raweth QP1, and the beginning of raweth QP1 v2 define received lengths, immediate or invalidation data, QP/MR handles, source MAC/QP data, SRQ/RQ work ids, RoCE IP version, metadata format, VLAN/CFA metadata, checksum/error parsing fields, and completion statuses.

## Control Flow

There is no C runtime control flow in this chunk. The control flow is an encoded firmware/hardware protocol:

1. Driver code initializes command and completion/event queues using `cmdq_init`, doorbell structures, and queue producer/consumer indices.
2. The driver posts a command record whose first bytes match `cmdq_base` or a command-specific extension. `opcode`, `cmd_size`, `cookie`, `resp_size`, and `resp_addr` drive firmware command dispatch and response placement.
3. Firmware writes a CREQ entry such as a command-specific `creq_*_resp`, a generic `creq_qp_event`, or a sideband-size response indicating that additional result data is available at the response DMA address.
4. For resource lifecycle operations, returned xids/context sizes from create commands become later inputs to modify/query/destroy commands and to WQE/CQE handling.
5. Data-path producer flow uses SQ/RQ WQE records. The driver fills a WQE variant, appends SGEs or inline data into the `data[]` area or following slots, updates producer indices, and rings the relevant doorbell.
6. Hardware writes CQEs whose `cqe_type_toggle` selects the concrete CQE layout and whose status/flags determine how the consumer translates firmware status into RDMA work-completion semantics.
7. Asynchronous hardware events arrive through CREQ records and use event/status/reason enums to route QP, CQ, function, and resource-exhaustion handling.

Important branch conditions are therefore external to this chunk but keyed by these fields: command `opcode`, CREQ `type`/`event`, CQE type masks, status enums, QP state masks, capability flags from `creq_query_func_resp_sb`, and TLV `MORE`/`REQUIRED` flags.

## State And Data Effects

- This header has no mutable state, but it defines the on-wire and in-DMA state that the driver and firmware share.
- Command state includes cookies, response DMA addresses, firmware resource ids, xids, page-table roots, queue sizes, PBL levels, PBL page sizes, steering tags, PD ids, CQ/SRQ/QP ids, and function/VF selectors.
- QP state is represented through create flags, QP types, modify masks, state transitions, access rights, PSNs, retry/RNR timers, MTU, MAC/GID/VLAN path fields, congestion-control enablement, external stats contexts, scheduler queues, UDP source ports, and rate limits.
- CQ and RQ/SQ state is represented through PBL descriptors, queue sizes, consumer indices, opaque work ids, SQ/RQ/SRQ work request ids, CQE toggle bits, and status fields.
- Memory-registration state is represented through MRW type, local/remote access flags, keys, virtual addresses, sizes, PBL pointers, page size logs, and bind/window metadata.
- Function/device capability state is captured by `creq_query_func_resp_sb`; other driver code uses these flags to enable or avoid features such as optimized modify QP, HW retransmission, CQ coalescing, v2 CQE parsing, extended stats contexts, PBL page-size controls, and rate limiting.
- Statistics state is exposed in DMA sideband buffers and stats contexts, not accumulated by this header.
- Reserved fields and bit masks are part of the ABI state contract: callers must zero or preserve fields as required by firmware even though the header itself does not enforce that.

## Dependencies

- Direct include dependency: `<linux/bnge/hsi.h>`.
- Kernel fixed-endian types such as `__le16`, `__le32`, and `__le64` must be available through Linux headers.
- Local BNG users visible in this repository include:
  - `sources/linux/drivers/infiniband/hw/bng_re/bng_fw.c`, which includes this header and consumes CREQ event/capability definitions.
  - `sources/linux/drivers/infiniband/hw/bng_re/bng_res.h` and `bng_res.c`, which include this header and use capability constants such as `CREQ_QUERY_FUNC_RESP_SB_MAX_SRQ_EXTENDED`.
  - `sources/linux/drivers/infiniband/hw/bng_re/bng_tlv.h`, which includes this header for TLV-shaped command/response layouts.
- Closely related `bnxt_re` code in the tree uses the same or related HSI names for verbs, queue sizing, WQE construction, CQE parsing, debugfs reporting, and command-response handling. That code is a useful semantic analogue, but this chunk belongs to the `bng_re` driver and should not be assumed to have identical runtime behavior.
- Firmware and hardware are implicit dependencies. Numeric opcodes, bit positions, sizes in comments, and structure layout/order must match the generated HSI source used by the device firmware.

## Risks And Invariants

- This file is explicitly generated. Manual edits to field order, struct size, masks, shifts, or numeric enum values risk breaking the firmware ABI while still compiling cleanly.
- Structure packing is implicit through field choices and ordering. Adding padding, changing field types, or compiling under incompatible layout assumptions would corrupt command, WQE, CQE, or sideband interpretation.
- All multi-byte values are little-endian. Consumers must convert appropriately and must not treat `__le*` fields as host-endian integers.
- Masks and shifts must be applied consistently. Many fields share a storage word, such as page size plus level, VLAN id plus TPID/enables, state plus notification bits, QP function ids, CQE type plus toggle, and metadata plus high source-QP bits.
- Common command and CREQ header fields are duplicated in each command-specific struct. Any divergence between the base layout and specific structs would make generic posting or response code unsafe.
- Capability gates matter. Features such as v3 WQEs, CQE v2 metadata, optimized transmit, HW retransmission, extended stats contexts, CQ coalescing, rate limiting, mirror config, and RoCE config should be used only after the associated capability fields say they are supported.
- Some enums have gaps or non-obvious spellings inherited from generated input, for example `SEND_W_IMMEAD`, raweth QP1 parser values, and sparse event opcodes. Cleanup or renaming would break existing token references.
- Query/modify TLVs have `MORE` and `REQUIRED` flags and per-TLV `length`/`total_size` fields. Incorrect chaining or length handling can make firmware reject CC configuration or misparse later TLVs.
- The chunk contains both legacy and v3 WQE/CQE layouts. Consumers must choose the correct layout for the negotiated device generation and queue mode; interpreting a v3 CQE as legacy or vice versa will corrupt completions.
- CQE status enums differ by CQE type. A shared numeric status translation must account for the specific CQE record being parsed.
- The chunk ends inside `struct cq_res_raweth_qp1_v2`; any syntactic, size, or parser validation limited to this chunk will see an incomplete struct by design.

## Unresolved Cross-Chunk References

- Lines after 5907 contain the remainder of `struct cq_res_raweth_qp1_v2`, subsequent CQE/event/queue/table definitions, and the closing `#endif`. This chunk cannot validate the final size or all fields of that raweth QP1 v2 CQE.
- The BNG runtime code that posts commands, fills WQEs, parses CQEs, and handles CREQ events is outside this chunk. In this repository the main visible local references are in `bng_fw.c`, `bng_res.*`, and `bng_tlv.h`.
- The generator and authoritative firmware HSI specification are not present in this chunk, so the rationale for reserved fields, opcode gaps, and exact generated names remains external.
- The meaning of some imported base definitions from `<linux/bnge/hsi.h>` is outside this file.
- Later chunks may define notification queues, PTU tables, or additional completion structures that interact with the command/resource ids and CQE formats introduced here.
