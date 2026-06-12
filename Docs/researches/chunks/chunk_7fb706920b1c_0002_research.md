# Chunk Research: chunk_7fb706920b1c_0002

Source: `sources/linux/drivers/infiniband/hw/bng_re/bng_roce_hsi.h`
Line range: 5908-6450

## Scope

This chunk is the tail of the Broadcom NetXtreme RoCE hardware/software interface header. It defines packed wire-format entries and bitfield constants for completion queue entries, notification queue entries, read/atomic request tracking records, and PTU page-table entries. It contains no executable functions; the API surface is the set of C structs and `#define` masks consumed by the rest of the driver when programming or decoding DMA-backed hardware rings.

The range begins in the middle of `struct cq_res_raweth_qp1_v2` and ends with the header guard close. The opening fields and some mask definitions for the v2 raw Ethernet QP1 CQE live in the preceding chunk.

## APIs And Data Layouts

### Raw Ethernet QP1 v2 CQE tail

Lines 5908-5958 finish `struct cq_res_raweth_qp1_v2`:

- `raweth_qp1_flags2` metadata format values include action record pointer, tunnel ID, CHDR data, and header offset. `META_FORMAT_LAST` is `HDR_OFFSET`, so v2 does not advertise the v3 `VNIC_ID` format found later in this chunk.
- `IP_TYPE`, `COMPLETE_CHECKSUM_CALC`, `CS_OK_MASK`, and `COMPLETE_CHECKSUM_MASK` define checksum and IP-family/status extraction from `raweth_qp1_flags2`.
- `cfa_metadata2` is a raw 32-bit metadata payload.
- `cqe_type_toggle` carries the CQE ownership toggle and CQE type selector. Type value is `RES_RAWETH_QP1` at `(0x3 << 1)`.
- `status` enumerates v2 raw Ethernet receive completion errors: local access, hardware local length, local protection, local QP operation, memory management operation, work-request flushed, and hardware flush.
- `flags` currently exposes SRQ-vs-RQ source selection.
- `raweth_qp1_payload_offset_srq_or_rq_wr_id` combines a 20-bit SRQ/RQ WR ID, 4 bits of CFA metadata1 including TPID selection/validity, and an 8-bit payload offset.

### Generic CQE control entries

`struct cq_terminal` at lines 5960-5978 is a 32-byte terminal CQE containing `qp_handle`, send and receive consumer indices, a CQE type/toggle byte, a status byte, and reserved fields. Its only status value is OK. The CQE type value is terminal `(0xe << 1)`.

`struct cq_cutoff` at lines 5980-5998 is a 32-byte cut-off CQE with three reserved 64-bit words, `cqe_type_toggle`, status, and reserved trailer fields. Besides the common toggle and CQE type bits, it defines `RESIZE_TOGGLE_MASK` over bits 5-6. This suggests consumers must preserve/extract resize state separately from the normal CQE ownership toggle.

### CQE v3 request and receive formats

`struct cq_req_v3` at lines 6000-6031 describes v3 send/request completions:

- Carries `qp_handle`, `sq_cons_idx`, and an `opaque` value returned from the work request.
- `cqe_type_toggle` has the standard toggle, type mask/shift, v3 request type value `(0x8 << 1)`, and a `PUSH` bit at `0x20`.
- `status` maps transport and local error conditions including bad response, local length/QP/protection/memory-management errors, remote invalid request/access/operation errors, RNR retry exhaustion, transport retry exhaustion, flushed WR, and CQ overflow.

`struct cq_res_rc_v3` at lines 6033-6068 describes v3 reliable-connected receive completions:

- Payload fields include `length`, `imm_data_or_inv_r_key`, `qp_handle`, `mr_handle`, and `opaque`.
- `flags` encode SRQ source, immediate data presence, invalidate-key presence, and whether the operation is SEND or RDMA WRITE.
- `status` includes OK, local length/QP/protection/access errors, remote invalid request, flushed WR, hardware flush, and overflow.

`struct cq_res_ud_v3` at lines 6070-6111 describes v3 unreliable datagram receive completions:

- `length` is 14 bits, followed by `src_qp_high`, `imm_data`, `qp_handle`, `src_mac[3]`, `src_qp_low`, and `opaque`.
- `src_qp_high` plus `src_qp_low` form the remote source QP number, while the three `__le16` MAC words encode the source MAC as hardware presents it.
- `flags` encode SRQ source, immediate data, unused bits, and RoCE IP version values: v1, v2 IPv4, and v2 IPv6.
- Error status coverage is narrower than `cq_req_v3`, focused on local receive errors, flushed/hardware flush, and overflow.

`struct cq_res_raweth_qp1_v3` at lines 6113-6218 is a v3 raw Ethernet QP1 receive CQE. It is more metadata-heavy than the UD/RC formats:

- `length` is 14 bits.
- `raweth_qp1_flags_cfa_metadata1` combines a packet `ERROR` bit, inner type (`ITYPE`) values for IP/TCP/UDP/FCoE/RoCE/ICMP/PTP, and CFA metadata1 TPID/valid bits.
- `raweth_qp1_errors` separates checksum bits, tunnel packet parse errors, and outer packet parse errors. Outer packet errors include bad L3 version/header length/TTL, total-length errors, UDP total error, L4 header/option length issues, and L4 SUPAR CRC.
- `cfa_metadata0` exposes VLAN ID, DE, and priority.
- `raweth_qp1_flags2` contains IP/L4 checksum calculated bits for outer and tunnel headers, metadata format values, IP type, complete checksum calculation, tunnel IP type, and full 16-bit complete checksum.
- `cfa_metadata2` is another 32-bit metadata payload.
- `cqe_type_toggle` uses v3 raw Ethernet type `(0xb << 1)`.
- `status` is receive-oriented: OK, hardware local length, local QP/protection, flushed, hardware flush, and overflow.
- `flags` only exposes SRQ source; `raweth_qp1_payload_offset` is a separate byte in v3, unlike the combined v2 tail field.
- `opaque` closes the 32-byte entry.

`struct cq_res_ud_cfa_v3` at lines 6220-6286 is a v3 UD receive completion variant with CFA metadata:

- Starts with `length`, `cfa_metadata0`, `imm_data`, and a combined `qid_cfa_metadata1_src_qp_high` word.
- The combined word encodes QID, unused bits, CFA metadata1 TPID/valid bits, and source QP high byte.
- It carries `cfa_metadata2`, `src_mac[3]`, `src_qp_low`, `cqe_type_toggle`, status, flags, and `opaque`.
- `flags` combine SRQ source, immediate-data presence, RoCE IP version, and metadata format. Metadata formats mirror raw Ethernet v3 and include `VNIC_ID`.

### Notification queue entries

`struct nq_base` at lines 6288-6308 is the generic 16-byte NQ entry view:

- `info10_type` has a 6-bit type and a 10-bit info field.
- Supported type constants are CQ notification, SRQ event, DBQ event, QP event, function event, and NQ reassign.
- `info63_v[2]` provides a 64-bit-ish payload where bit 0 is valid and the rest is info payload.

Specialized NQ entry layouts follow:

- `struct nq_cn` at lines 6310-6324 represents CQ notifications. It includes type/toggle bits, `cq_handle_low`, valid bit, and `cq_handle_high`.
- `struct nq_srq_event` at lines 6326-6343 represents SRQ threshold events. It includes type/toggle, event code, SRQ handle low/high, and valid bit.
- `struct nq_dbq_event` at lines 6345-6368 represents doorbell queue threshold events. It includes DB PFID, DB DPI, valid bit, and a combined DB type/DB XID field.
- `struct nq_reassign` at lines 6370-6382 represents NQ reassignment notifications. It carries CQ handle low/high and valid bit.

The base view includes QP and function event type values, but this chunk only defines specialized layouts for CQ notification, SRQ event, DBQ event, and reassign. QP/function event layouts must be defined elsewhere or handled through a generic view.

### XRRQ request tracking entries

`struct xrrq_irrq` at lines 6384-6404 is a 32-byte inbound read/atomic request record:

- `credits_type` packs request type bit and credits field.
- Type values distinguish read request from atomic request.
- `psn` and `msn` are 24-bit fields.
- `va_or_atomic_result`, `rdma_r_key`, and `length` provide the memory/atomic payload context.

`struct xrrq_orrq` at lines 6406-6426 is the outbound counterpart:

- `num_sges_type` packs request type and SGE count.
- `length`, `psn`, and `end_psn` describe the outstanding request range.
- `first_sge_phy_or_sing_sge_va`, `single_sge_l_key`, and `single_sge_size` describe the first or single SGE.

These layouts are ABI declarations only in this chunk; no local code in the visible `bng_re` tree directly references the struct names.

### PTU page table entries

`struct ptu_pte` at lines 6428-6438 is a 64-bit page table entry stored as two `__le32` words. It defines:

- `VALID` bit 0.
- `LAST` bit 1.
- `NEXT_TO_LAST` bit 2.
- Unused low bits 3-11.
- Page address bits 12-63 through `PAGE_MASK`.

`struct ptu_pde` at lines 6440-6448 is a 64-bit page directory entry stored as two `__le32` words. It defines:

- `VALID` bit 0.
- Unused low bits 1-11.
- Page address bits 12-63 through `PAGE_MASK`.

`bng_res.c` uses `PTU_PTE_VALID`, `PTU_PTE_LAST`, and `PTU_PTE_NEXT_TO_LAST` when filling PBL/PDL pages for hardware queues. I did not find direct references to `struct ptu_pte`, `struct ptu_pde`, `PTU_PTE_PAGE_MASK`, or the PDE macros in the visible driver subset.

## Control Flow

There is no direct control flow in this range. Runtime behavior comes from external ring producers/consumers interpreting these fields:

- CQ polling code is expected to read `cqe_type_toggle`, validate ownership via the toggle bit, classify the CQE using `*_CQE_TYPE_MASK` and `*_CQE_TYPE_*` values, then decode the matching struct and status/flags.
- CQ terminal and cut-off entries are control completions rather than normal work completions. Terminal entries expose SQ/RQ consumer indices; cut-off entries expose resize toggles.
- NQ handling is expected to view entries through `nq_base` or a type-specific struct, test the valid bit, dispatch on the 6-bit type, and reconstruct handle values from low/high words where needed.
- PBL construction in `bng_res.c` sets PTU PTE valid bits for page pointers and marks last/next-to-last queue pages, creating the state that firmware/hardware later walks through the PTU layout.

## State And Invariants

- CQE structs in this chunk are documented as `size:256b/32B`; NQ structs are `size:128b/16B`; PTU entries are `size:64b/8B`. Any compiler packing, alignment, or field type change would break the hardware ABI.
- Multi-byte fields use little-endian kernel types (`__le16`, `__le32`, `__le64`). Consumers must use endian conversion before arithmetic or bit extraction on non-native-endian systems.
- CQE ownership and classification are colocated in `cqe_type_toggle`. Bit 0 is the toggle, bits 1-4 are type, and some entries use higher bits for entry-specific state such as push or resize toggle.
- Several fields are packed composites rather than independent values: raw Ethernet v2 `raweth_qp1_payload_offset_srq_or_rq_wr_id`, UD-CFA v3 `qid_cfa_metadata1_src_qp_high`, NQ DBQ `db_type_db_xid`, PTU 64-bit page words, and the XRRQ type/count/credit fields.
- `*_LAST` constants act as enum sentinels but are not counts. Code must compare against exact encoded values, not iterate from zero and assume all intervening values are valid.
- PTU page addresses assume 4 KiB alignment because page address masks start at bit 12. The low bits are consumed by validity and queue-end markers.

## Dependencies

- Depends on Linux fixed-width/endian types (`u8`, `__le16`, `__le32`, `__le64`) from surrounding kernel headers included before or by this header.
- The header is consumed by the `bng_re` driver as the RoCE HSI ABI definition. `bng_res.c` directly uses `PTU_PTE_VALID`, `PTU_PTE_LAST`, and `PTU_PTE_NEXT_TO_LAST` to build queue page lists.
- `bng_res.h` rings NQ doorbells using `DBC_DBC_TYPE_NQ` and `DBC_DBC_TYPE_NQ_ARM`, tying notification queue entries from this chunk to the doorbell path, though those DBC constants are defined outside this line range.
- `bng_dev.c` allocates an NQ ring for the CREQ path via `RING_ALLOC_REQ_RING_TYPE_NQ`, MSI-X ring IDs, and doorbell offsets. The actual NQ entry decoding is not present in this chunk.
- CQE/NQE type values in this chunk must align with firmware-generated entries and with any poll/dispatch logic elsewhere in the driver.

## Risks And Edge Cases

- The line range starts mid-struct. A merged report must reconnect lines 5908-5958 to the earlier `cq_res_raweth_qp1_v2` fields; otherwise the v2 raw Ethernet layout appears incomplete.
- V2 and v3 raw Ethernet CQEs have similar names but different packing. V2 combines payload offset and WR ID in a 32-bit field, while v3 uses separate `raweth_qp1_payload_offset` and `opaque` fields. Reusing v2 extraction against v3 entries would corrupt completions.
- Status numeric values are not uniform across CQE types. For example, v2 raw Ethernet uses `WORK_REQUEST_FLUSHED_ERR` at `0x7`, while v3 receive formats use `0xd`; generic status translation must branch by CQE type/version.
- `CQ_CUTOFF_RESIZE_TOGGLE_MASK` overlaps the upper bits of `cqe_type_toggle`; code that only masks toggle/type may accidentally drop resize state or misclassify entries if it assumes higher bits are always zero.
- `src_mac[3]` as `__le16` words is ABI-driven and not naturally byte-addressed. Formatting it as a normal MAC address requires careful endian/order handling.
- PTU entries are represented as two `__le32` words but page masks are 64-bit. Writers in `bng_res.c` appear to store `dma_addr_t` values through `dma_addr_t **`; any mismatch between entry width, host pointer width, DMA address width, and endian expectations is a high-risk ABI area.
- `PTU_PTE_LAST` and `PTU_PTE_NEXT_TO_LAST` are only set for `BNG_HWQ_TYPE_QUEUE` in the visible allocation path. Any other ring type needing those markers would depend on external setup not visible in this chunk.
- Many reserved and unused bits are explicitly masked. Producers should zero them and consumers should mask them out; treating a full field as a plain enum risks future hardware-extension incompatibility.

## Unresolved Cross-Chunk References

- The beginning of `struct cq_res_raweth_qp1_v2`, including its opening comment and early fields, is before line 5908.
- Earlier CQE versions and common CQE base/type definitions likely appear before this range and are needed to map all completion formats in one dispatcher.
- NQ QP event and function event type values are listed in `nq_base`, but specialized layouts for those event types are not visible in this chunk.
- The code that polls CQ/NQ rings and translates status values into InfiniBand work completion statuses is outside this chunk or absent from the visible direct references.
- The constants `DBC_DBC_TYPE_NQ`, `DBC_DBC_TYPE_NQ_ARM`, `RING_ALLOC_REQ_RING_TYPE_NQ`, and queue-level macros used with PTU entries are defined outside this range.
- The hardware/firmware contract that explains CFA metadata formats, CHDR data, VNIC ID, QID, and tunnel checksum semantics is not included in this header slice.
