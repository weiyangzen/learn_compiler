# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_hmc.h

Source group: `group-002488-2f0142133a45`
Grouped report: `Docs/researches/groups/group-002488-2f0142133a45_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_hmc.h`

This header defines the HMC data model, constants, refcount macros, and register-programming macros used by the HMC allocation code.

Important symbols and configuration:
- Core geometry/constants: `I40E_HMC_PD_CNT_IN_SD`, `I40E_HMC_DIRECT_BP_SIZE` (2 MiB), `I40E_HMC_PAGED_BP_SIZE` (4 KiB), `I40E_HMC_MAX_BP_COUNT`.
- Bookkeeping structs: `i40e_hmc_obj_info`, `i40e_hmc_bp`, `i40e_hmc_pd_entry`, `i40e_hmc_pd_table`, `i40e_hmc_sd_entry`, `i40e_hmc_sd_table`, `i40e_hmc_info`.
- Entry typing: `enum i40e_sd_entry_type` distinguishes invalid/paged/direct SD entries.
- Hardware programming helpers: `I40E_SET_PF_SD_ENTRY`, `I40E_CLEAR_PF_SD_ENTRY`, `I40E_INVALIDATE_PF_HMC_PD`.
- Address range helpers: `I40E_FIND_SD_INDEX_LIMIT` and `I40E_FIND_PD_INDEX_LIMIT` derive SD/PD ranges from FPM object base/size/count.

Dependencies and integration role:
- Pulls in allocation, MMIO, and register definitions via `i40e_alloc.h`, `i40e_io.h`, and `i40e_register.h`.
- Acts as the shared ABI between HMC management code and LAN-specific HMC configuration/queue-context code.

Risks and study notes:
- Refcount macros are raw increment/decrement expressions with no underflow protection.
- The register macros are statement-style macros, not functions; repeated-argument side effects would be dangerous if callers passed nontrivial expressions.
- `I40E_FIND_*_LIMIT` computes inclusive-to-exclusive ranges via `(limit - 1) / size + 1`; off-by-one reasoning here is central to understanding object coverage.
