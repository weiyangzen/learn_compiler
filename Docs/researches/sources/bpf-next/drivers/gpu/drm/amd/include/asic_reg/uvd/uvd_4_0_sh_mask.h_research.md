# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_0_sh_mask.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_0_sh_mask.h`
- Purpose: field definitions for UVD 4.0 registers, covering essentially the full operational surface of the decoder block.
- Important symbols/configuration: same major domains as UVD 3.1 appear, including CGC, LMI, MPC, VCPU, RBC, semaphore timeout handling, PGFSM, and address configuration registers; masks are written with explicit hex width and `L` suffixes.
- Dependencies/integration: intended to be used with `uvd_4_0_d.h`; reuse across nearby versions is tempting because many names match 3.1/4.2, but the safe contract is generation-local.
- Risks: this is a very large generated mask table with no semantic grouping beyond naming, so wrong-register/wrong-field mistakes are easy during manual debugging; integer-width issues remain relevant for large masks and addresses.
- Study notes: for practical study, the most informative clusters are `SOFT_RESET`, `CGC_*`, `LMI_CTRL/LMI_STATUS`, `RBC_*`, and `VCPU_CNTL`, since those govern bring-up, reset, memory behavior, and firmware execution.
