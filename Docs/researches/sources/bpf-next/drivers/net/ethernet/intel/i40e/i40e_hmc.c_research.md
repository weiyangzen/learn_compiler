# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_hmc.c

Source group: `group-002488-2f0142133a45`
Grouped report: `Docs/researches/groups/group-002488-2f0142133a45_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_hmc.c`

This file manages low-level HMC backing storage bookkeeping: segment descriptors (SDs), page descriptors (PDs), backing-page allocation, reference counts, and removal/invalidation flows.

Important symbols and configuration:
- SD creation: `i40e_add_sd_table_entry()` allocates either a paged PD page (`I40E_HMC_PAGED_BP_SIZE`) or a direct backing page (`direct_mode_sz`), initializes the `i40e_hmc_sd_entry`, and bumps SD/BP refcounts.
- PD creation: `i40e_add_pd_table_entry()` allocates or installs a backing page for a paged SD, writes the physical page descriptor into the PD page, and updates `i40e_hmc_pd_entry`.
- Removal path split: `i40e_remove_pd_bp`, `i40e_prep_remove_sd_bp`, `i40e_remove_sd_bp_new`, `i40e_prep_remove_pd_page`, `i40e_remove_pd_page_new`. “prep” helpers drop software refcounts/valid bits; “new” helpers perform PF hardware invalidation and DMA freeing.

Dependencies and integration role:
- Depends on `i40e_alloc.h` allocation helpers, `i40e_debug.h` logging, and HMC register/macro definitions from `i40e_hmc.h`/`i40e_type.h`.
- Serves as the reusable allocator/backend for higher-level HMC users such as LAN HMC setup in `i40e_lan_hmc.c`.

Risks and study notes:
- Refcounting is manual and unchecked beyond zero/nonzero use; callers must pair add/remove correctly.
- Removal is PF-only in `*_new()` helpers (`is_pf` gate returns `-EOPNOTSUPP` for non-PF), so VF support is intentionally absent here.
- `i40e_remove_pd_bp()` frees the PD metadata array only when `pd_table->ref_cnt` reaches zero; that lifetime coupling is important when reading teardown flows.
- Hardware invalidation happens by zeroing PD entries or clearing SD entries plus explicit PF cache invalidation macros, so ordering matters.
