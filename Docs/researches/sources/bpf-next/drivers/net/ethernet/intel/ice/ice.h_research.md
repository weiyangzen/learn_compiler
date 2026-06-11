# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice.h

Source group: `group-002494-ec8cf0a4eb8f`
Grouped report: `Docs/researches/groups/group-002494-ec8cf0a4eb8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice.h`
- Purpose: central driver header defining major constants, enums, PF/VSI/vector structures, inline helpers, and a broad function prototype surface.
- Important symbols/configuration: `struct ice_pf` aggregates hardware state, devlink regions/port, eswitch, dynamic port xarrays, MSI-X limits, health reporters, and shared adapter pointer; `struct ice_vsi` carries netdev/rings/queue maps/RSS/channel state plus a tagged config group containing `port_info`, `vf`/`sf`, flags, and type; helper inlines like `ice_get_main_vsi()`, `ice_is_adq_active()`, `ice_set_rdma_cap()`, `ice_clear_rdma_cap()` are widely relied on.
- Dependencies: includes a large slice of Linux networking/kernel headers and many internal ICE subsystem headers, including `devlink/health.h`, making it the dependency root for most of the driver.
- Integration role: establishes the ABI between driver submodules. The devlink, aRFS, scheduler, RDMA, eswitch, and adapter code in this work item all pivot on the PF/VSI definitions here.
- Risks: this header is extremely broad, so structural changes have high blast radius; PF/VSI tagged unions/groups require callers to respect type/state invariants; helpers like `ice_get_main_vsi()` returning `pf->vsi[0]` encode non-obvious architectural assumptions.
- Study notes: for this subset, focus on `struct ice_pf`, `struct ice_vsi`, `enum ice_pf_flags`, `ICE_MIN_MSIX`, `ICE_BW_KBPS_DIVISOR`, and the helpers used directly by devlink/aRFS code.
