# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_devlink.h

Source group: `group-002487-5231410be7ef`
Grouped report: `Docs/researches/groups/group-002487-5231410be7ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_devlink.h`
- Purpose: small header exporting the devlink/PF allocation and registration API.
- Important symbols: declarations for `i40e_alloc_pf`, `i40e_free_pf`, `i40e_devlink_register/unregister`, `i40e_devlink_create_port/destroy_port`.
- Dependencies/integration: included by driver code that manages PF object lifetime and devlink hookup.
- Risks/study notes: minimal interface header; the important architectural point is that PF allocation is tied to `devlink_alloc`, not plain `kzalloc`.
