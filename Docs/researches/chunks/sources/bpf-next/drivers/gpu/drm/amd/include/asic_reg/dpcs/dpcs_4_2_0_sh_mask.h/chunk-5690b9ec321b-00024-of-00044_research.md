## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for DPCS 4.2.0. It contains only C preprocessor constants: per-register field shift values and bit masks. The visible region covers DPCS system raw lanes 2 and 3, then begins the always-on raw lane 0 block.

Important symbol pattern:

- Register field names are encoded as `DPCSSYS_CR2_<block>_<register>__<field>__SHIFT` and `...__MASK`.
- Masks are 16-bit-oriented values with `L` suffix, usually covering bits `0..15`, with explicit `RESERVED_*` fields.
- Visible blocks include:
  - `RAWLANE2_DIG_PCS_XF_*` and `RAWLANE3_DIG_PCS_XF_*`: PCS transmit/receive override, PCS input/output, RX adaptation, equalization, lane number, test/ATE, loopback, and termination controls.
  - `RAWLANE2_DIG_FSM_*` and `RAWLANE3_DIG_FSM_*`: lane FSM override/status, fast calibration/adaptation flags, calibration status, lock bits, DCC status, and OCLA controls.
  - `RAWLANE2_DIG_IRQ_CTL_*` and `RAWLANE3_DIG_IRQ_CTL_*`: interrupt status, clear, and mask bits for RX/TX reset/request, rate, pstate, adaptation, phase calibration, loopback, DCC on-demand, and lane transceiver mode.
  - `RAWLANE2_DIG_PMA_XF_*` and `RAWLANE3_DIG_PMA_XF_*`: PMA-side lane, supervisor, TX/RX override, MPHY, RTUNE, and RX adaptation override fields.
  - `RAWAONLANE0_DIG_*`: always-on lane adaptation/status registers such as AFE/DFE offsets, RX adaptation values, IQ phase adjustment, MPLL coarse tune/status, fast flags, adaptation control words, MPLL disable, TX/RX disable override, LOS mask, and RX signal-detect filter control.

Dependencies are implicit: this header provides constants consumed by AMDGPU display/PHY register access code elsewhere. It has no functions, types, includes, or runtime dependencies in this chunk. Integration depends on matching companion register-address headers and register accessor macros that combine these `__SHIFT`/`_MASK` constants with MMIO read-modify-write operations.

The main implementation risk is correctness of generated register metadata. A wrong mask or shift can silently program the wrong hardware bit, especially because many adjacent fields are single-bit override enable/value pairs. Reserved masks are present and should not be written unless caller code intentionally preserves or clears them according to hardware guidance. Another risk is lane-copy drift: lane 2 and lane 3 blocks are mostly structurally identical, so copy/paste or generation errors would be hard to notice by inspection.

Study notes:

- Treat this as ABI-like hardware interface data, not ordinary logic.
- Most control registers use value/en pairs, for example `*_OVRD_VAL` plus `*_OVRD_EN`; setting only the value bit likely has no effect without the enable bit.
- IRQ registers are split into status, clear, and mask definitions; code using them must distinguish `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK`.
- Calibration/adaptation terms recur across PCS, PMA, FSM, and AON views: `FAST_RX_*`, `ADAPT_*`, `DFE_*`, `CTLE_*`, `VCO_*`, `REF_LD_VAL`, `MPLL*`.
- The chunk ends mid-definition at `DPCSSYS_CR2_RAWAONLANE0_DIG_RX_SIGDET_FILT_CTRL__RESERVED_15_4_MASK`, so the complete mask value and any following fields are not visible here.
