# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce112/dce112_hwseq.c

Source group: `group-001426-2e9302b25a1e`
Grouped report: `Docs/researches/groups/group-001426-2e9302b25a1e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce112/dce112_hwseq.c`
- Purpose: thin DCE11.2 specialization layer over DCE11 hardware sequencing.
- Important symbols/config:
  - `reg_offsets[]`/`HW_REG_CRTC()` adapt CRTC register indexing for DCE11.2’s six controllers.
  - `dce112_init_pte()` programs `DVMM_PTE_REQ` chunking, similar to DCE11 but without the `UNP_DVMM_PTE_CONTROL` writes.
  - `dce112_enable_display_power_gating()` overrides only the power-gating implementation, including post-BIOS reset of `CRTC_MASTER_UPDATE_MODE`.
  - `dce112_hw_sequencer_construct()` calls `dce110_hw_sequencer_construct()` then swaps one function pointer.
- Dependencies/integration:
  - Relies almost entirely on DCE11 code; only power gating is variant-specific.
  - Uses DCE11.2 register headers `dce_11_2_d.h` and `dce_11_2_sh_mask.h`.
- Risks:
  - Assumes “all registers used by dce11.2 match those in dce11 in offset and structure” except for the overridden power-gating path; if that assumption drifts, inherited logic could silently misprogram hardware.
  - The power-gating function always resets master update mode for any controller, unlike DCE11’s underlay/controller guard logic.
- Study notes:
  - This file is a good example of the inheritance model in this subsystem: construct from DCE11, then patch only the divergent hook.
  - Compare `dce112_init_pte()` with `dce110_init_pte()` to see what was simplified between variants.
