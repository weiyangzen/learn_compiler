# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_sp.h

Source group: `group-001974-7a1632984b87`
Grouped report: `Docs/researches/groups/group-001974-7a1632984b87_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_sp.h`

- Purpose: public slow-path API/types header. It defines the software-side shapes for device attributes, PD/GID/AH/MR objects, statistics, congestion-control settings, and the function prototypes implemented by `qplib_sp.c`.
- Important symbols/configuration:
  - Device limits/capabilities: `struct bnxt_qplib_dev_attr`, `FW_VER_ARR_LEN`, `BNXT_QPLIB_NUM_GIDS_SUPPORTED`, `BNXT_QPLIB_MAX_OUT_RD_ATOM`, `BNXT_QPLIB_MAX_CQ_WQES`.
  - Core objects: `bnxt_qplib_pd`, `bnxt_qplib_gid`, `bnxt_qplib_gid_info`, `bnxt_qplib_ah`, `bnxt_qplib_mrw`, `bnxt_qplib_frpl`.
  - MR access flags: `BNXT_QPLIB_ACCESS_*`, `BNXT_QPLIB_MR_ACCESS_MASK`, `BNXT_QPLIB_FR_PMR`, `BNXT_QPLIB_RSVD_LKEY`.
  - Statistics/config payloads: `bnxt_qplib_roce_stats`, `bnxt_qplib_ext_stat`, `bnxt_qplib_cc_param_ext`, `bnxt_qplib_cc_param`.
  - Operational limits: `BNXT_VAR_MAX_WQE`, `BNXT_VAR_MAX_SLOT_ALIGN`, `BNXT_VAR_MAX_SGE`, `BNXT_RE_MAX_RQ_WQES`, `BNXT_STATIC_MAX_SGE`.
- Dependencies: includes `<rdma/bnxt_re-abi.h>` and refers to types defined elsewhere in qplib headers (`struct bnxt_qplib_res`, `struct bnxt_qplib_ctx`, `struct bnxt_qplib_hwq`, `struct bnxt_qplib_rcfw`, `struct ib_umem`).
- Integration role: this is the caller-facing header for upper driver layers. It exposes the software representation of slow-path resources and the firmware-command entry points needed to create/update them.
- Risks:
  - The structs are ABI-sensitive inside the driver stack; field widths and semantics must stay aligned with firmware command expectations.
  - Capability flags are stored raw (`dev_cap_flags`, `dev_cap_flags2`) and interpreted by inline helpers elsewhere, so meaning is distributed.
  - `bnxt_qplib_roce_stats` mixes many hardware counters in a flat struct; readers must know which ones are raw vs postprocessed by the implementation.
- Study notes: use this header as the semantic index for `qplib_sp.c`: nearly every exported function there fills or consumes one of these structs.
