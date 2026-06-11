# Research: sources/bpf-next/drivers/infiniband/hw/bng_re/bng_roce_hsi.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_roce_hsi.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/infiniband/hw/bng_re/bng_roce_hsi.h/chunk-b5f11823ba7e-00001-of-00002_research.md` |
| 2 | 262144-288138 | `Docs/researches/chunks/sources/bpf-next/drivers/infiniband/hw/bng_re/bng_roce_hsi.h/chunk-b5f11823ba7e-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b5f11823ba7e-00001-of-00002`

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_roce_hsi.h`

Generated Broadcom RoCE HSI header defining the firmware/hardware ABI for the `bng_re` InfiniBand/RDMA driver. The visible chunk is entirely declarations: little-endian wire structs, doorbell formats, command queue messages, completion/event responses, WQE/CQE layouts, stats blocks, and bit masks/shifts.

Important symbols are grouped around hardware interfaces: `tx_doorbell`, `rx_doorbell`, `cmpl_doorbell`, and `status_doorbell`; generic command/completion headers `cmdq_base`, `creq_base`, `creq_qp_event`, `creq_func_event`; lifecycle commands such as `cmdq_initialize_fw`, `cmdq_deinitialize_fw`, `cmdq_query_version`, `cmdq_query_func`, and `cmdq_set_func_resources`; RDMA objects `cmdq_create_qp`, `cmdq_modify_qp`, `cmdq_create_srq`, `cmdq_create_cq`, `cmdq_register_mr`, `cmdq_add_gid`, `cmdq_create_ah`; and data-path layouts for `sq_*`, `rq_*`, and `cq_*` records. V3 send/receive WQE variants are visible and appear to support newer variable-size WQE behavior, opaque fields, inline length fields, and additional operations such as `sq_change_udpsrcport_v3`.

The only visible include is `<linux/bnge/hsi.h>`, while the file relies on kernel fixed-width endian types like `__le16`, `__le32`, and `__le64`. Integration-wise, this header is the contract between driver code and firmware/device queues: command producers fill `cmdq_*` structs, completions are decoded through `creq_*`, send/receive queues use `sq_*`/`rq_*`, and CQ polling decodes `cq_*` entries via type/toggle/status fields.

Configuration/capability surface is broad. `cmdq_initialize_fw` carries page-directory addresses, resource counts, per-VF limits, stats context, and driver/HSI version fields. `creq_query_func_resp_sb` exposes device limits and feature flags including resize QP, congestion-control generations, extended stats, optimized transmit, CQE v2, batch QP operations, PNO flags, eRoCE DSCP classes, rate limits, and page-size support. RoCE congestion control is represented by base query/modify structs plus TLV extensions for gen1/gen2 and extended gen1/gen2 parameters.

Risks are mostly ABI fragility. The comments declare exact sizes, but the visible code has no local static layout checks in this chunk. Field order, implicit padding, endian conversions, and mask/shift use must match firmware exactly. Many fields pack multiple values into one integer, so callers must consistently mask reserved bits and shift values correctly. Several names preserve generated spellings such as `IMMEAD`; these should be treated as ABI names, not cleaned up manually. The chunk ends mid-definition inside `cq_res_raweth_qp1_v2`, so later CQE fields and any closing declarations are not visible.

Study notes: read this as a hardware schema, not hand-written logic. Start with the queue model: doorbells notify hardware, `cmdq_*` configures resources, `creq_*` reports command completion/events, `sq_*`/`rq_*` are posted WQEs, and `cq_*` are polled completions. For debugging, focus on opcode/event/status constants first, then the packed masks for the specific command or CQE being decoded.

### Chunk 2: `chunk-b5f11823ba7e-00002-of-00002`

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_roce_hsi.h`

This chunk is hardware/software interface ABI for the `bng_re` RoCE/Infiniband driver. It defines packed-looking 16B/32B/8B hardware descriptors using fixed little-endian fields plus masks/shifts for decoding completion queue entries, notification queue entries, read/atomic request tracking entries, and page table entries.

Important visible symbols include CQE formats: `cq_terminal`, `cq_cutoff`, `cq_req_v3`, `cq_res_rc_v3`, `cq_res_ud_v3`, `cq_res_raweth_qp1_v3`, and `cq_res_ud_cfa_v3`. These expose CQE type/toggle fields, status codes, SRQ/RQ flags, immediate/invalidate/RDMA flags, packet checksum/error metadata, RoCE IP version values, CFA metadata, VLAN/TPID fields, source QP/MAC data, and opaque driver handles. Earlier visible trailing definitions also continue `cq_res_raweth_qp1_v2`.

Notification queue structs are `nq_base`, `nq_cn`, `nq_srq_event`, `nq_dbq_event`, and `nq_reassign`. They encode event type IDs such as CQ notification, SRQ event, DBQ event, QP/function event, and NQ reassignment, plus validity bits and split low/high handles.

`xrrq_irrq` and `xrrq_orrq` model inbound/outbound read or atomic request queue entries with type bits, credits or SGE count, PSN/MSN ranges, virtual/physical address fields, keys, and lengths. `ptu_pte` and `ptu_pde` define 64-bit page table entries/directories as two `__le32` words with valid/last/page-address masks.

Dependencies are kernel integer/endian types such as `u8`, `__le16`, `__le32`, and `__le64`. The file is ABI-sensitive: consumers must use little-endian accessors and the provided masks/shifts rather than C bitfields.

Integration role: this header is likely shared by low-level queue handling code that posts work, polls CQs, handles async notifications, decodes hardware status, and manages memory translation tables for the `bng_re` device.

Risks and study notes: descriptor sizes and field offsets are critical; changing types or ordering would break hardware ABI. Several logical fields are packed into shared words, sometimes with split 64-bit values, so decoding must preserve endian conversion order. Status enums differ by CQE type, so generic completion handling must branch on `CQE_TYPE` before interpreting `status` or flags. Raw Ethernet/QP1 entries carry dense packet metadata and error masks, making checksum/offload handling especially easy to misdecode.
