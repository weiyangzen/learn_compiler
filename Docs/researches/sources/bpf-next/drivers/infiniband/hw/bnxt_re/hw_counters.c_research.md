# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/hw_counters.c

Source group: `group-001972-23625f2ab376`
Grouped report: `Docs/researches/groups/group-001972-23625f2ab376_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/hw_counters.c`
- Purpose: RDMA hardware statistics publication and PMA MAD counter translation.
- Important symbols: `bnxt_re_stat_descs[]` names the exported counters; `bnxt_re_ib_get_hw_stats()` fills `rdma_hw_stats`; `bnxt_re_assign_pma_port_counters()` and `_ext_counters()` translate internal stats into IB PMA reply formats.
- Dependencies: RDMA MAD/PMA headers, PCI function extraction, `qplib` stat-query routines (`bnxt_qplib_get_roce_stats()`, `bnxt_qplib_qext_stat()`), and DMA-backed context stats from `rdev->qplib_ctx.stats.dma`.
- Integration role: bridges three stats sources: generic traffic counters from context memory, RoCE error counters from firmware, and extended RoCE packet counters when supported.
- Risks: `bnxt_re_ib_get_hw_stats()` returns the number of counters, not `rc`, even after query failures; failures instead clear `BNXT_RE_FLAG_ISSUE_ROCE_STATS`. Counter semantics vary by chip generation and VF/PF mode, especially PMA packet/data sourcing.
- Study notes: some exported counters are aggregates rather than direct HW fields, e.g. `BNXT_RE_REQ_CQE_ERROR`, `BNXT_RE_RESP_CQE_ERROR`, and `BNXT_RE_RESP_REMOTE_ACCESS_ERRS`.
