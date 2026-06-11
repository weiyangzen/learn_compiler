## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for DPCS 4.2.0 DisplayPort/PHY control. It contains only C preprocessor constants: each hardware register field has a `__SHIFT` and a `_MASK` macro, mostly for 16-bit register windows with `0x0000FFFFL`-style masks.

Important visible symbol groups:

- `DPCSSYS_CR2_RAWAONLANE0_DIG_*` through `RAWAONLANE3_DIG_*`: per-lane analog/digital PHY fields.
- `DPCSSYS_CR2_RAWAONLANEX_DIG_*`: lane-generic variants mirroring the per-lane definitions.
- `DPCSSYS_CR2_SUPX_DIG_*`: supervisor/common PLL and reference-clock control fields.

Key register areas represented:

- RX adaptation and calibration: `RX_ADPT_IQ`, `RX_ADPT_ATT`, `RX_ADPT_VGA`, `RX_ADPT_CTLE`, `RX_ADPT_DFE_TAP1..5`, `RX_ADAPT_DONE`, `RX_ADAPT_FOM`.
- DFE/AFE offsets: many `DFE_*_VDAC_OFST`, `AFE_*_IDAC_OFST`, ref-level and phase-adjust fields.
- Signal detect: `RX_SIGDET_CAL`, `RX_SIGDET_HF_CODE`, `RX_SIGDET_LF_CODE`, `RX_SIGDET_CONFIG`, `RX_SIGDET_FILT_CTRL`, `SIGDET_OUT_*`.
- Overrides: `RX_OVRD_OUT_1..3`, `TXRX_OVRD_IN`, `LANE_XCVR_MODE_OVRD_IN`, `REFCLK_OVRD_IN`, MPLL override registers.
- PLL / clocking: `MPLLA_*`, `MPLLB_*`, `MPLL_DISABLE`, `MPLL_BG_CTL`, HDMI/divider override fields, SSC peak and step-size fields.
- Fast-path control flags: `FAST_FLAGS` and `FAST_FLAGS_2` expose many skip/fast calibration bits such as `FAST_RX_ADAPT`, `FAST_TX_DCC_CAL`, `FAST_RX_SIGDET_CAL`.

Dependencies are not visible in this chunk: there are no includes, types, functions, structs, or helper macros here. Integration is by macro name convention: other AMD DRM register access code can combine these masks and shifts with register addresses from companion headers to build read/modify/write values.

Risks and maintenance notes:

- This is hardware-contract code; changing masks or shifts changes MMIO programming semantics.
- Reserved masks are explicitly listed and should generally be preserved when updating fields.
- The file repeats nearly identical layouts for lanes `0..3` and `X`; copy/paste or generator drift would be hard to spot manually.
- Names contain hardware/generator spellings like `TRESH` and `SIGDEF`; consumers must use them exactly.
- The provided chunk starts and ends mid-file, so surrounding guards, register address definitions, and final macro completion are not visible.
