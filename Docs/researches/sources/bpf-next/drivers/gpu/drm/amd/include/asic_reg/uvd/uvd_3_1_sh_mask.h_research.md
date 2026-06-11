# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_3_1_sh_mask.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_3_1_sh_mask.h`
- Purpose: exhaustive field mask/shift definitions for the UVD 3.1 register set.
- Important symbols/configuration: major domains are semaphore protocol, GPCOM/VCPU messaging, UDEC/MIF address-configuration bitfields, CGC gating/status/control, LMI coherency/urgency/swap control, MPC debug/muxing, VCPU control/reset bits, RBC ring-buffer sizing/pointers, timeout counters, PGFSM power-state controls, and `UVD_FW_STATUS` firmware outcome flags.
- Dependencies/integration: this is the semantic layer for `uvd_3_1_d.h`; it lets driver code assemble register values and decode status without magic numbers.
- Risks: many fields are hardware-policy bits rather than simple state, so bad defaults can hang or starve the block; duplicated address-config layouts across multiple registers invite abstraction, but copy/paste mistakes are likely if done manually.
- Study notes: `UVD_FW_STATUS` is especially important for boot diagnostics, while `LMI_CTRL`, `CGC_*`, and `SOFT_RESET` look central for suspend/resume and fault recovery paths.
