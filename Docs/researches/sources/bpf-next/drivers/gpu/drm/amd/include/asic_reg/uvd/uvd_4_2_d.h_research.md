# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_2_d.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_2_d.h`
- Purpose: UVD 4.2 address header, structurally very close to UVD 3.1 and 4.0.
- Important symbols: it retains the same main register families as 3.1, including semaphore/GPCOM, UDEC address config, CGC, LMI, MPC, VCPU, RBC, timeout/status, PGFSM/power, and indexed MIF/CGC registers.
- Dependencies/integration: pairs with `uvd_4_2_sh_mask.h`; because symbol coverage is near-identical to 3.1, this header mainly exists to keep per-generation address maps isolated.
- Risks: identical names across generations hide the real hazard, which is version mismatch rather than missing symbols; code review should check header selection, not just symbol presence.
- Study notes: this file is best read as a compatibility layer artifact: stable block topology, generation-specific address source of truth.
