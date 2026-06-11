# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_fp.h

Source group: `group-001973-36d7250b46ca`
Grouped report: `Docs/researches/groups/group-001973-36d7250b46ca_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_fp.h`
- Purpose: shared fast-path ABI header. It defines qplib-side SRQ/QP/CQ/NQ data structures, software WQE/CQE representations, queue constants, and inline helpers used by both the fast path and higher driver layers.
- Important symbols/configuration: `struct bnxt_qplib_swqe` is the software work-request format; `struct bnxt_qplib_qp`, `bnxt_qplib_q`, `bnxt_qplib_cq`, `bnxt_qplib_srq`, and `bnxt_qplib_nq` are the main runtime objects; `BNXT_QPLIB_SWQE_TYPE_*`, `BNXT_QPLIB_SWQE_FLAGS_*`, CQ coalescing defaults, and `BNXT_QPLIB_NQE_MAX_CNT` define key behavior/capacity knobs.
- Dependencies: includes `rdma/bnxt_re-abi.h` and assumes many firmware structure definitions/macros from `roce_hsi.h` via consumers. Temporary helper structs like `sq_ud_ext_hdr` and `sq_rdma_ext_hdr` exist because the wire-layout header is incomplete for this code.
- Integration role: this header is effectively the contract between verbs code, qplib object management, and the firmware-facing builders/parsers in `qplib_fp.c`. Several fields are firmware-layout-sensitive, especially WQE sizing, PSN search metadata, CQE decoding, and NQ doorbell rules.
- Risks: many constants are hardware ABI assumptions rather than abstract policy. The queue helpers intentionally permit “false full” behavior. QP1 header buffer sizes, inline limits, and slot calculations are correctness-critical. Because temporary wire helper structs live here, future `roce_hsi.h` changes could create silent layout drift.
- Study notes: start with `bnxt_qplib_swqe`, `bnxt_qplib_q`, `bnxt_qplib_qp`, and `bnxt_qplib_cqe`; then read the inline helpers at the end, especially slot/depth math and variable-WQE checks. The comments on `flush_lock` explain a core concurrency model used by CQ polling and error handling.
