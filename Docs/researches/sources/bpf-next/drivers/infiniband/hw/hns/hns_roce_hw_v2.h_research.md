# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_hw_v2.h

Source group: `group-001988-0f1757a615d0`
Grouped report: `Docs/researches/groups/group-001988-0f1757a615d0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_hw_v2.h`

- Purpose: hardware contract header for HNS RoCE v2/v3. It defines queue/context structures, bitfield locations, command opcodes, constants, capability record layouts, CMQ descriptor formats, EQ/CQ/MPT/QP/SRQ register-field mappings, and small inline helpers used by the `.c` implementation.
- Important symbols/configuration:
  - Hardware sizing/config constants: `HNS_ROCE_V2_MAX_RC_INL_INN_SZ`, `HNS_ROCE_V2_QPC_TIMER_ENTRY_SZ`, `HNS_ROCE_V2_PAGE_SIZE_SUPPORTED`, hop-number defaults, EQ/CQ period defaults, `HNS_AEQ_POLLING_BUDGET`, free-MR workaround sizes/timeouts.
  - WQE/CQE opcodes and doorbell enums: `HNS_ROCE_V2_WQE_OP_*`, receive opcode enums, `HNS_ROCE_V2_SQ_DB`..`HNS_ROCE_V2_CQ_DB_NOTIFY`, CQE status enums.
  - CMQ/admin definitions: `enum hns_roce_opcode_type`, `hns_roce_cmd_return_status`, `struct hns_roce_cmq_desc`, `struct hns_roce_v2_cmq_ring`, `struct hns_roce_v2_cmq`.
  - ABI-critical layout structs: `hns_roce_v2_cq_context`, `hns_roce_srq_context`, `hns_roce_v2_qp_context`, `hns_roce_v2_qp_context_ex`, `hns_roce_v2_cqe`, `hns_roce_v2_mpt_entry`, `hns_roce_v2_ud_send_wqe`, `hns_roce_v2_rc_send_wqe`, `hns_roce_eq_context`, plus query/command payload structs.
  - Field macros: `CQC_FIELD_LOC`, `QPC_FIELD_LOC`, `QPCEX_FIELD_LOC`, `MPT_FIELD_LOC`, `CQE_FIELD_LOC`, `SRQC_FIELD_LOC`, `DB_FIELD_LOC`, and many `FOO_BAR` accessors. These are the real schema for the hardware mailbox/context ABI.
  - Private driver state: `struct hns_roce_v2_priv`, `struct hns_roce_link_table`, `struct hns_roce_v2_free_mr`, `struct hns_roce_dip`, `struct fmea_ram_ecc`.
  - Inline helper: `hns_roce_write64()` guards MMIO doorbells against reset/doorbell-disable state via HNAE3 ops.
- Dependencies:
  - Pulls in `linux/bitops.h`, `hnae3.h`, and `hns_roce_bond.h`.
  - Assumes shared macros/types from other HNS headers, especially `FIELD_LOC`, `hns_roce_dev`, `hns_roce_qp`, and HEM/page helpers.
- Integration role:
  - Serves as the shared ABI description between driver code and RoCE engine firmware/hardware.
  - Gives the `.c` file almost all of its symbolic meaning: every `hr_reg_write/read` in the implementation depends on these field-location macros and packed struct definitions.
  - Also exposes a small public surface for bond helpers and QP destroy entrypoints used elsewhere.
- Risks and tricky areas:
  - This file is layout-sensitive. Any change to struct packing, field ranges, shifts, or enum values can corrupt hardware programming without compiler warnings.
  - It mixes v2 and v3/HIP09-specific constants in one header; callers must gate usage correctly by device revision.
  - Many limits are encoded as magic hardware values or derived shifts; misuse can cause page-table misconfiguration or invalid CQ/QP contexts.
- Study notes:
  - Treat this as the hardware schema reference, not just a helper header.
  - The most important areas to map while reading the `.c` file are `QPC_*`, `CQC_*`, `SRQC_*`, `MPT_*`, `CQE_*`, and CMQ opcode definitions.
  - The field macros are the key to decoding every mailbox/context update path in the implementation.
