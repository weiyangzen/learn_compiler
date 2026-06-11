# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_res.h

Source group: `group-001974-7a1632984b87`
Grouped report: `Docs/researches/groups/group-001974-7a1632984b87_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_res.h`

- Purpose: central resource-model header for the Broadcom RoCE qplib layer. It defines chip families, queue/page-table layouts, doorbell metadata, resource tables, hardware queue state, and the exported resource-management API used by the rest of the driver.
- Important symbols/configuration:
  - Chip IDs and generation helpers: `CHIP_NUM_*`, `bnxt_qplib_is_chip_gen_p5()`, `bnxt_qplib_is_chip_gen_p7()`, `bnxt_qplib_is_chip_gen_p5_p7()`.
  - Resource limits: `BNXT_RE_MAX_*`, MRW-count variants, max context entry sizes.
  - Doorbell encoding: `BNXT_QPLIB_DBR_VALID`, epoch/toggle shifts, `bnxt_qplib_ring_db*()`, `bnxt_qplib_ring_prod_db()`, `bnxt_qplib_armen_db()`, `bnxt_qplib_srq_arm_db()`.
  - Queue/PBL model: `bnxt_qplib_hwq`, `bnxt_qplib_pbl`, `enum bnxt_qplib_pbl_lvl`, `bnxt_qplib_hwq_attr`, `bnxt_qplib_get_qe()`, `bnxt_qplib_get_prod_qe()`, producer/consumer increment helpers.
  - Global resource containers: `bnxt_qplib_res`, `bnxt_qplib_ctx`, `bnxt_qplib_chip_ctx`, `bnxt_qplib_sgid_tbl`, `bnxt_qplib_dpi_tbl`.
  - Capability helpers: `_is_ext_stats_supported()`, `_is_hw_retx_supported()`, `_is_alloc_mr_unified()`, relaxed-ordering / CQ-coalescing / rate-limit helpers.
- Dependencies: includes `<linux/bnxt/ulp.h>` and relies on many hardware-interface constants/types from other headers (`RING_ALLOC_REQ_RING_TYPE_*`, `DBC_*`, `CMPL_DOORBELL_*`, `CREQ_QUERY_FUNC_RESP_*`, `struct ib_umem`, PCI/netdevice types). It also declares `bnxt_qplib_gid_zero`, defined in `qplib_sp.c`.
- Integration role: this is the shared contract between queue/resource allocation code, slow-path firmware command code, and interrupt/doorbell paths. Almost every RoCE object eventually hangs off `bnxt_qplib_res` or `bnxt_qplib_ctx`.
- Risks:
  - Ring/doorbell correctness depends on exact epoch/toggle bit handling across wraparound.
  - `bnxt_qplib_get_qe()` does raw pointer arithmetic over page-backed buffers; any mismatch in `qe_ppg`, `element_size`, or page sizing will corrupt accesses.
  - Several helpers encode firmware ABI details directly in headers, so HSI drift would have wide impact.
  - Locking is explicit but sparse here: `hwq.lock`, `pd_tbl_lock`, `dpi_tbl_lock`; callers must know which structures are safe to mutate concurrently.
- Study notes: read this header first to understand the object graph and doorbell ABI, then map the exported functions to their implementations in `qplib_sp.c` and the allocator/RCFW code not shown here.
