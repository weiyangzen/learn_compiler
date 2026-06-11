# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux_regs.h

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux_regs.h`
- Purpose: register definition header for Intel DP AUX channel MMIO registers and bitfields across platform generations.
- Important symbols/config:
  - Address macros for AUX control/data registers: `DP_AUX_CH_CTL()`, `DP_AUX_CH_DATA()`, `PCH_DP_AUX_CH_*`, `XELPDP_DP_AUX_CH_*`.
  - Generation-specific channel remapping via `__xe2lpd_aux_ch_idx()`.
  - Control/status bits such as `DP_AUX_CH_CTL_SEND_BUSY`, `DONE`, `TIME_OUT_ERROR`, message-size fields, precharge/sync pulse fields.
  - `XE2LPD_PICA_PW_CTL` power-well control definitions.
- Dependencies:
  - Uses MMIO helper macros from `intel_display_reg_defs.h`.
  - Expects AUX channel enums/macros like `AUX_CH_A`, `AUX_CH_USBC1`.
- Integration role:
  - Provides the low-level ABI between i915 display code and AUX hardware blocks.
  - Shared register vocabulary for AUX transfer engine programming.
- Risks:
  - Heavy platform-conditional address mapping; wrong channel index logic would silently hit wrong MMIO addresses.
  - Some fields are generation-overloaded (`BIT(14/13/12/11)` meanings differ), so callers must be display-version aware.
- Study notes:
  - Useful as a hardware map, not as behavior. Pair with the AUX transfer implementation to see how these fields are actually programmed.
