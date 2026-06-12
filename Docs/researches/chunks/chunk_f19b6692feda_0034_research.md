# Chunk Research: chunk_f19b6692feda_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 80296-82707

## Scope

This chunk is part of a generated AMDGPU DPCS ASIC register bitfield header. It exports preprocessor macros only: each visible hardware register field is represented as a `__SHIFT` macro and usually a matching `_MASK` macro. There are no C functions, structs, enums, storage definitions, inline helpers, or runtime branches in this slice.

The chunk contains 2,178 `#define` lines across 235 visible register blocks. All visible names are under the `DPCSSYS_CR4_` namespace, so this slice documents the CR4 display/PHY register bank rather than CR0-CR3 or later banks.

## API Surface

The public API is the macro namespace consumed by AMD display and PHY code when assembling or extracting register fields. The macros are constants, not callable APIs, but they form a compile-time contract with register address definitions elsewhere in the same generated ASIC register set.

Major exported groups in this chunk:

- `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_*`: MPLLB SSC, PMIX, divider, fractional-N update, sync, SSC peak, and step-size field masks. The chunk starts mid-block at `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2__MPLLB_WORD_DIV2_EN__SHIFT`.
- `DPCSSYS_CR4_SUP_DIG_MPLLA_DIV_CLK_ASIC_IN`, `DPCSSYS_CR4_SUP_DIG_MPLLA_HDMI_CLK_ASIC_IN`, `DPCSSYS_CR4_SUP_DIG_MPLLB_DIV_CLK_ASIC_IN`, and `DPCSSYS_CR4_SUP_DIG_MPLLB_HDMI_CLK_ASIC_IN`: divided-clock and HDMI clock selection fields for both MPLL A and MPLL B.
- `DPCSSYS_CR4_SUP_DIG_ASIC_IN`, `LVL_ASIC_IN`, and `BANDGAP_ASIC_IN`: supervisor-level PHY reset, reference clock, test, RTUNE handshake, MPLL state, voltage/reference level, and bandgap enable fields.
- `DPCSSYS_CR4_SUP_DIG_MPLLA_*` and `DPCSSYS_CR4_SUP_DIG_MPLLB_*`: charge-pump, analog, power-control, status, timer, calibration, DAC, and SSC spread-type fields for both PLLs. Most A/B blocks mirror each other.
- `DPCSSYS_CR4_SUP_ANA_*`: analog prescaler, RTUNE, bandgap, switch/power measurement, MPLL miscellaneous, override, ATB, control, and reserved registers.
- `DPCSSYS_CR4_SUP_DIG_RTUNE_*`: RTUNE debug/config/status, set values, observed status values, counters, and TX calibration code fields.
- `DPCSSYS_CR4_SUP_DIG_ANA_*_OVRD_OUT` and related status macros: digital-to-analog override output fields for MPLLA, MPLLB, RTUNE, bandgap, PMIX, and aggregate analog status.
- `DPCSSYS_CR4_LANE0_*`: lane 0 digital ASIC lane/TX override and status macros, TX power-state sequencing, DCC DAC access, TX clock alignment, LBERT, RX status/match/stat counters, analog TX override/status, and analog TX control registers.
- `DPCSSYS_CR4_LANE1_*`: lane 1 digital ASIC lane/TX/RX override macros, RX equalization and CDR/VCO ASIC inputs, RX/TX status outputs, OCLA, TX power-state sequencing, DCC DAC access, TX clock alignment, LBERT, and the beginning of RX power-control P-state fields.

## Control Flow

There is no executable control flow in this chunk. The only ordering is the generated register-map order:

1. Supervisor digital and analog CR4 definitions.
2. MPLLA/MPLLB duplicated field layouts.
3. Clock/reset and RTUNE definitions.
4. Supervisor analog override/status definitions.
5. Lane 0 digital, TX power, RX statistic, and analog TX definitions.
6. Lane 1 digital, RX/TX override, TX power, and initial RX power definitions.

Runtime control flow lives in downstream driver code that includes this header and uses these macros with register read/write helpers. This chunk only supplies bit positions and masks.

## State Model

No software state is stored here. The macros describe hardware register state:

- PLL state: enable, standby, fractional-N configuration, spread-spectrum settings, PMIX, divider, DAC, lock timers, calibration, and status fields.
- Supervisor state: PHY reset, reference clock selection/enable, burn-in/powerdown test controls, RTUNE request/acknowledge, bandgap/reference controls, and analog measurement routing.
- Lane state: per-lane override enable bits, requested lane rate/width/P-state, TX polarity/invert, data enable, resets, loopback, beacon, TX power-state controls, DCC DAC command/acknowledge fields, LBERT pattern/test controls, RX status match/stat collection, RX equalization and CDR/VCO controls, and RX power-state enables/resets.
- Reserved fields are explicitly named and masked in many registers, especially `RESERVED_15_8`, `RESERVED_15_10`, `RESERVED_15_2`, `RESERVED_15_9`, and `RESERVED_15_14`. Downstream code should preserve or intentionally program these bits according to hardware guidance, not infer semantics from the macro names.

## Dependencies

This header depends only on the C preprocessor and its include guard from the start of `dpcs_4_2_3_sh_mask.h`. The chunk itself introduces no includes.

Functional dependencies are external:

- Matching register address macros are expected in the companion DPCS register offset/header files for ASIC version `dpcs_4_2_3`.
- Downstream AMDGPU display/PHY code must pair these `_MASK` and `__SHIFT` macros with register access helpers to pack and unpack bitfields.
- Macro names encode hardware register and field identity. Consumers depend on exact spelling and numeric mask/shift constants; there is no type checking.

## Risks

- The chunk starts inside `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2`; shifts for `MPLLB_SSC_EN`, `MPLLB_SSC_UP_SPREAD`, and `MPLLB_PMIX_EN` are in the previous chunk, while their masks are visible here. A per-file merge must join adjacent chunks before claiming complete coverage of that register.
- The chunk ends inside `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`; only the first two `__SHIFT` macros are in range. The remaining shifts and all masks for this register continue after line 82707.
- Because this is generated register metadata, manual edits are high risk. A one-bit mask or shift error can silently program the wrong hardware field.
- A/B PLL and lane 0/lane 1 blocks are highly repetitive. Copy/paste or generator drift can produce plausible but incorrect macro names or values that are hard to catch by compilation alone.
- Reserved masks are exposed as writable constants. Downstream callers that use broad writes instead of masked read-modify-write may alter reserved hardware bits.
- The macros use `L`-suffixed integer constants and are untyped. Expression width and sign behavior are usually safe for these 16-bit masks, but consumers should still avoid assumptions beyond the constants provided.

## Unresolved Cross-Chunk References

- Previous chunk: complete beginning of `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2`, including the block comment and the first three shift macros at lines 80292-80295.
- Next chunk: rest of `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P1`, plus following lane 1 RX power-control blocks.
- Whole-file context: companion address-register definitions and downstream users are outside this chunk, so actual read/write paths, initialization sequences, and hardware sequencing constraints cannot be verified from this slice alone.
