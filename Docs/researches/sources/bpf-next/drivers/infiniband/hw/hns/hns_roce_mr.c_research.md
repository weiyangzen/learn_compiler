# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_mr.c

Source group: `group-001989-6ace521efa5e`
Grouped report: `Docs/researches/groups/group-001989-6ace521efa5e_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_mr.c`
- Purpose: memory-region and memory-translation-region management for HNS RoCE, covering DMA MR, user MR, FRMR, re-registration, and PBL/MTT construction.
- Important symbols/configuration: `hw_index_to_key()` / `key_to_hw_index()` encode MR keys; `alloc_mr_key()` reserves MTPT state and table slots; `alloc_mr_pbl()` builds PBL-backed `hns_roce_mtr`; `hns_roce_mr_enable()` writes MTPT and issues `CREATE_MPT`; `hns_roce_mtr_create()` is the general allocator/mapping engine for user or kernel buffers; adaptive tuning happens in `get_best_page_shift()` and `get_best_hop_num()`.
- Dependencies: uses `ib_umem`, HEM list/table APIs, command mailbox APIs, RDMA scatterlist helpers, and HW callbacks such as `write_mtpt`, `frmr_write_mtpt`, `rereg_write_mtpt`, and optional `dereg_mr`.
- Integration role: provides the MR operations attached from `hns_roce_main.c` and underpins other objects that need mapped memory through the generic `hns_roce_mtr` abstraction.
- Risks: `rereg_user_mr()` destroys hardware state before rebuilding, so recovery from mid-path failure is delicate; direct-mode MTR assumes contiguous DMA pages; adaptive hop/page-size logic is complex and tightly coupled to device caps; FRMR creation uses `mtt_only` then later `map_mr_sg()`, so deferred mapping correctness matters.
- Study notes: separate three layers mentally: MR key/MTPT allocation, PBL/MTR allocation, and final MTPT programming. The MTR helpers are reusable infrastructure, not MR-specific business logic only.
