# Research: sources/bpf-next/drivers/infiniband/hw/irdma/hmc.c

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/hmc.c`
- Purpose: implements Host Memory Cache object lifecycle: map resource ranges to segment/page descriptors, allocate DMA-backed backing pages, program/clear SDs through CQP, and tear them down.
- Important symbols: `irdma_find_sd_index_limit()` / `irdma_find_pd_index_limit()` translate HMC object index ranges into SD/PD ranges using `IRDMA_HMC_DIRECT_BP_SIZE` and `IRDMA_HMC_PAGED_BP_SIZE`; `irdma_hmc_sd_one()` and `irdma_hmc_sd_grp()` build `irdma_update_sds_info` batches; `irdma_sc_create_hmc_obj()` / `irdma_sc_del_hmc_obj()` are the main public entry points.
- Dependencies: relies on `struct irdma_hmc_info` / SD/PD structures from `hmc.h`, register bitfields from `irdma.h`, DMA alloc/free APIs, and `dev->cqp->process_cqp_sds` plus helpers like `irdma_add_sd_table_entry()`, `irdma_add_pd_table_entry()`, `irdma_remove_pd_bp()`.
- Integration role: this is the allocator/programmer layer underneath device bring-up in `hw.c`; PBLE setup in `pble.c` also reuses the SD/PD table primitives here.
- Risks/study notes: several paths mutate refcounts and validity bits separately from hardware programming, so unwind correctness matters. `irdma_remove_pd_bp()` invalidates PF PD cache using `idx` instead of `rel_pd_idx`, which is worth double-checking against register semantics. `irdma_hmc_sd_one()` writes into `sdinfo.entry` without zeroing `sdinfo`, so structure layout assumptions matter.
