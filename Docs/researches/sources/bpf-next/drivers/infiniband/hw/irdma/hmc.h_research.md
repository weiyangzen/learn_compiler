# Research: sources/bpf-next/drivers/infiniband/hw/irdma/hmc.h

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/hmc.h`
- Purpose: declares HMC constants, resource enums, in-memory SD/PD/HMC bookkeeping structures, and public HMC APIs.
- Important symbols: `enum irdma_hmc_rsrc_type` defines all tracked object classes; `enum irdma_sd_entry_type` separates paged vs direct backing; `struct irdma_hmc_info` is the top-level HMC state including `sd_table` and `sd_indexes`.
- Configuration constants: `IRDMA_HMC_MAX_BP_COUNT`, `IRDMA_HMC_PD_CNT_IN_SD`, `IRDMA_HMC_DIRECT_BP_SIZE`, `IRDMA_HMC_PAGED_BP_SIZE`, `IRDMA_HMC_MAX_SD_COUNT` drive sizing and descriptor math across the implementation.
- Dependencies: pulls in `defs.h`; exposed APIs are consumed by bring-up/teardown (`hw.c`) and PBLE management (`pble.c`).
- Risks/study notes: `sd_indexes` is a large fixed array used as a temporary worklist for add/remove operations, so callers must keep `add_sd_cnt`/`del_sd_cnt` bounded. `mem_loc` in `irdma_hmc_obj_info` is important because several code paths skip allocation when the object lives in local device memory.
