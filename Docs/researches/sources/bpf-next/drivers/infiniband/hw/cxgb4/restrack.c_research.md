# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/restrack.c

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/restrack.c`
- Purpose: driver-specific `restrack` dump support for cxgb4 QPs, CQs, CM IDs, and MRs via RDMA netlink.
- Key symbols/configuration: snapshot helpers `fill_sq()`, `fill_rq()`, `fill_cq()`, `fill_cqe()`, plus exported fillers `c4iw_fill_res_qp_entry()`, `c4iw_fill_res_cm_id_entry()`, `c4iw_fill_res_cq_entry()`, `c4iw_fill_res_mr_entry()`.
- Dependencies/integration: depends on RDMA restrack/netlink helpers, cxgb4 queue/CQE definitions from `t4.h`, endpoint structs from `iw_cxgb4.h`, and hardware TPTE reads via `cxgb4_read_tpte()`.
- Risks/study notes: user QPs/CQs are intentionally skipped because driver-side queue state is unavailable; dumps are partial snapshots, not full queue walks; CM-ID dumping copies endpoint state under mutex into temporary storage to avoid use-after-unlock; MR dump silently returns `0` after logging if TPTE read fails, so missing MR detail can mean hardware-read failure rather than no resource.
