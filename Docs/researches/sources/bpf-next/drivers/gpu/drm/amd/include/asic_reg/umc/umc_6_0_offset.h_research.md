# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_0_offset.h

Source group: `group-001557-a899aa19abef`
Grouped report: `Docs/researches/groups/group-001557-a899aa19abef_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_0_offset.h`
- Purpose: register offsets for a small UMC 6.0 channel interface.
- Important symbols/configuration: defines per-channel addresses for `EccCtrl`, `UMC_CONFIG`, and `UmcLocalCap` across channels 0-3, all with `BASE_IDX 0`; channel spacing is regular (`0x800` apart).
- Dependencies: pairs with `umc_6_0_sh_mask.h` and `umc_6_0_default.h`.
- Integration role: lets driver code index the same control/status registers per UMC channel for ECC enablement, DRAM readiness, and local capability reporting.
- Risks: sparse coverage means any richer UMC 6.0 handling must come from elsewhere; manual per-channel macro expansion invites channel-selection bugs.
- Study notes: the fixed stride across channels is the main structural clue if later code computes channel-relative addresses.
