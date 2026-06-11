## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_roce_hsi.h`

This chunk is hardware/software interface ABI for the `bng_re` RoCE/Infiniband driver. It defines packed-looking 16B/32B/8B hardware descriptors using fixed little-endian fields plus masks/shifts for decoding completion queue entries, notification queue entries, read/atomic request tracking entries, and page table entries.

Important visible symbols include CQE formats: `cq_terminal`, `cq_cutoff`, `cq_req_v3`, `cq_res_rc_v3`, `cq_res_ud_v3`, `cq_res_raweth_qp1_v3`, and `cq_res_ud_cfa_v3`. These expose CQE type/toggle fields, status codes, SRQ/RQ flags, immediate/invalidate/RDMA flags, packet checksum/error metadata, RoCE IP version values, CFA metadata, VLAN/TPID fields, source QP/MAC data, and opaque driver handles. Earlier visible trailing definitions also continue `cq_res_raweth_qp1_v2`.

Notification queue structs are `nq_base`, `nq_cn`, `nq_srq_event`, `nq_dbq_event`, and `nq_reassign`. They encode event type IDs such as CQ notification, SRQ event, DBQ event, QP/function event, and NQ reassignment, plus validity bits and split low/high handles.

`xrrq_irrq` and `xrrq_orrq` model inbound/outbound read or atomic request queue entries with type bits, credits or SGE count, PSN/MSN ranges, virtual/physical address fields, keys, and lengths. `ptu_pte` and `ptu_pde` define 64-bit page table entries/directories as two `__le32` words with valid/last/page-address masks.

Dependencies are kernel integer/endian types such as `u8`, `__le16`, `__le32`, and `__le64`. The file is ABI-sensitive: consumers must use little-endian accessors and the provided masks/shifts rather than C bitfields.

Integration role: this header is likely shared by low-level queue handling code that posts work, polls CQs, handles async notifications, decodes hardware status, and manages memory translation tables for the `bng_re` device.

Risks and study notes: descriptor sizes and field offsets are critical; changing types or ordering would break hardware ABI. Several logical fields are packed into shared words, sometimes with split 64-bit values, so decoding must preserve endian conversion order. Status enums differ by CQE type, so generic completion handling must branch on `CQE_TYPE` before interpreting `status` or flags. Raw Ethernet/QP1 entries carry dense packet metadata and error masks, making checksum/offload handling especially easy to misdecode.
