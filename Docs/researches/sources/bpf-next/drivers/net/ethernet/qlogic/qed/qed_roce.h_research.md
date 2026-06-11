# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_roce.h

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_roce.h`
- Purpose: declares the RoCE backend API and provides a config-guarded DPM/DCBX stub.
- Important symbols: prototypes for `qed_roce_setup()`, `qed_roce_stop()`, `qed_roce_init_hw()`, `qed_roce_alloc_cid()`, `qed_roce_destroy_qp()`, `qed_roce_query_qp()`, `qed_roce_modify_qp()`, plus `qed_roce_dpm_dcbx()`.
- Dependencies: relies on RDMA/QP types from surrounding headers.
- Integration role: interface layer between generic RDMA code and the RoCE-specific implementation.
- Risks: only `qed_roce_dpm_dcbx()` is config-guarded here; the rest assume RDMA build context.
- Study notes: small header; the behavioral complexity is entirely in `qed_roce.c`.
