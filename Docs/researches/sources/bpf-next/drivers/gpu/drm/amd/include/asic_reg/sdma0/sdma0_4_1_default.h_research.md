# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_1_default.h

Source group: `group-001528-545f8b204993`
Grouped report: `Docs/researches/groups/group-001528-545f8b204993_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_1_default.h`
Purpose: default/reset-value table for the SDMA0 4.1 register block, analogous to the 4.0 default header but for a different hardware revision.

Important symbols/configuration: it keeps the same major categories as 4.0 for global control, VM, `GFX_*`, `RLC0_*`, and `RLC1_*`, but visible differences matter: `VERSION_DEFAULT` becomes `0x00000401`, `POWER_CNTL_DEFAULT` changes to `0x4003c050`, `PUB_REG_TYPE2_DEFAULT` changes to `0x0fc66880`, and there is no `VF_ENABLE_DEFAULT`, no `PHASE2_QUANTUM_DEFAULT`, and no `PAGE_*` default block in this file.

Dependencies: version-matched with `sdma0_4_1_offset.h`. No 4.1 mask header is included in the prompt, so field interpretation is only partially visible via naming and cross-comparison.

Integration role: used by revision-specific driver paths to seed or validate SDMA0 4.1 hardware state. The changed and missing registers imply that reuse of 4.0 init assumptions would be unsafe.

Risks: the absence of several 4.0 registers is the main compatibility hazard. Code shared across revisions must not blindly reference `VF_ENABLE`, `PAGE_*`, or `PHASE2_QUANTUM` when bound to 4.1 metadata. Default-value drift in power-control-related registers suggests especially careful handling during bring-up and reset.

Study notes: compare this file directly with the 4.0 default header to identify the revision delta. The omissions are at least as important as the changed constants.
