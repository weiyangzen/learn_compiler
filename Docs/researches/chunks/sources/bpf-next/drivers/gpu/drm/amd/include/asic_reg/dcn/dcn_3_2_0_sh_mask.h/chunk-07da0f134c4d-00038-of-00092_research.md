## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield mask/shift header. It contains only preprocessor constants, mostly `#define ...__SHIFT` and `#define ..._MASK`, for 16-bit PHY/common/lane register fields. The visible region starts mid-register and ends mid-definition, so it should be treated as a partial view.

Purpose: provide symbolic bit positions and masks for low-level AMD display PHY programming. Driver code can combine these constants with register read/modify/write helpers to configure MPLL, analog control, common PHY firmware state, SRAM/boot control, power gating, lane TX controls, calibration, status counters, and TX analog override/status paths.

Important symbol groups:
- `C20_PHY_CR1_SUP_DIG_MPLLB_*`: MPLLB power control, lock/status, power-up timing, SSC/frational outputs, analog lock/DAC status.
- `C20_PHY_CR1_SUP_DIG_ANA_XF_*`: supervisor analog cross-interface fields, including BG/ref overrides, MPLLA/MPLLB analog status, override outputs, PMIX, RTUNE, and analog CREG fields.
- `C20_PHY_CR1_RAWCMN_DIG_*`: common digital control/status fields for reset, clock gating, MPLL config, ATE ALU access, firmware/static config status, context selection, MPLL fractional config, CTLE offsets, AON SRAM, calibration banks, RTUNE values, APB timeout, and metadata/SRAM record addresses.
- `C20_PHY_CR1_LANE0_DIG_*`: lane 0 ASIC override/input/output fields, TX power-state definitions, TX timing, TX DCC/statistics/clock alignment/LBERT/FIFO controls, and TX analog override/status fields.

Dependencies and integration role: this header depends only on the C preprocessor and integer constant consumers elsewhere in the AMD DRM display driver. It likely pairs with address-definition headers and register access macros that use the `__SHIFT`/`_MASK` naming convention. The visible file itself defines no functions, structs, enums, includes, or runtime logic.

Configuration model: each register field is represented by a shift and a mask, usually 16-bit-wide with `L` suffix constants. Many fields appear as value plus override-enable pairs, such as `*_OVRD_VAL` with `*_OVRD_EN`, indicating hardware paths where firmware/default behavior can be overridden by driver-programmed values.

Risks:
- These constants are hardware ABI-like data: incorrect masks or shifts can silently program wrong PHY bits.
- Reserved fields are explicitly named and masked; callers should preserve them during read/modify/write.
- Several register families are duplicated with small naming differences for MPLLA vs MPLLB and for override vs status paths, increasing copy/paste misuse risk.
- The chunk begins and ends mid-file, so include guards, generator provenance, full lane coverage, and adjacent register definitions are not visible.

Study notes: read this as a hardware register map, not handwritten control flow. Useful anchors are the suffixes: `*_CTL` for control, `*_STAT`/`*_STATUS` for observed state, `*_OVRD_*` for override plumbing, `*_CNTX_CFG_*` for context configuration, and `*_PSTATE_*`/`*_PWRUP_TIME_*` for PHY power sequencing.
