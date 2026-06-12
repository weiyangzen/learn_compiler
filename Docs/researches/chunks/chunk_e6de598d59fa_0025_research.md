# Chunk Research: chunk_e6de598d59fa_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 57220-59668

## Scope

This chunk is part of a generated AMD DPCS ASIC register shift/mask header. It contains preprocessor macros only: no C functions, structs, storage definitions, includes, or runtime branches. The visible API is the set of `#define` constants that name register bit positions (`__SHIFT`) and bit masks (`_MASK`) for DPCS CR2 raw always-on lane and supervisor registers.

The chunk contains 2,073 `#define` lines, split almost evenly between 1,036 shift constants and 1,037 mask constants across 377 visible register blocks. Register block comments use names such as `//DPCSSYS_CR2_RAWAONLANE1_DIG_FAST_FLAGS`, followed by field-level macros named `DPCSSYS_CR2_RAWAONLANE1_DIG_FAST_FLAGS__<FIELD>__SHIFT` and `DPCSSYS_CR2_RAWAONLANE1_DIG_FAST_FLAGS__<FIELD>_MASK`.

## APIs And Register Surface

The macros are consumed as compile-time constants by AMDGPU display/link code that performs register read-modify-write or bit extraction. The normal usage pattern is external to this chunk: callers combine an address macro from a companion register-offset header with these `_MASK` and `__SHIFT` macros to encode or decode hardware fields.

Visible register families:

- `DPCSSYS_CR2_RAWAONLANE0_*`: this chunk starts mid-block in lane0 `DIG_RX_OVRD_OUT_1`, then covers lane0 receive override, signal-detect, calibration-code, DCC, MPLL background, firmware config, transceiver-mode, and TX DCC config fields.
- `DPCSSYS_CR2_RAWAONLANE1_*`, `RAWAONLANE2_*`, and `RAWAONLANE3_*`: repeated per-lane definitions for analog front-end offsets, DFE offsets, RX adaptation values, fast-calibration flags, common calibration status, TX/RX override controls, LOS and signal-detect controls, stats, RX override outputs, calibration codes, DCC bank controls, firmware config, lane mode, and TX DCC config.
- `DPCSSYS_CR2_RAWAONLANEX_*`: a generic or indexed lane template mirroring the concrete lane blocks. It exposes the same field layout as the concrete lane register groups, likely used by code that computes per-lane register addresses or by generator tooling.
- `DPCSSYS_CR2_SUPX_*`: supervisor-level ID, reference-clock override, MPLLA/MPLLB divider and HDMI clock override, MPLLA override, spread-spectrum clocking, fractional-N, and charge-pump fields.

Key field groups and semantics visible from names:

- RX adaptation: `RX_ADPT_ATT`, `RX_ADPT_VGA`, `RX_ADPT_CTLE`, `RX_ADPT_DFE_TAP1` through `TAP5`, `RX_ADAPT_DONE`, and `RX_ADAPT_FOM`.
- DFE and slicer tuning: even/odd data, bypass, error, phase, and reference-level offsets plus `RX_SLICER_CTRL_EVEN` and `RX_SLICER_CTRL_ODD`.
- Calibration state and bypass controls: `FAST_FLAGS`, `FAST_FLAGS_2`, `LANE_CMNCAL_MPLL_STATUS`, `LANE_CMNCAL_RCAL_STATUS`, RX DCC calibration code registers, and TX DCC bank controls.
- Signal detect and squelch: `RX_SIGDET_CAL`, HF/LF code registers, `RX_SIGDET_CONFIG`, `RX_SIGDET_FILT_CTRL`, `SIGDET_OUT_OVRD`, `SIGDET_OUT_IN`, and `RX_OVRD_OUT_1` through `RX_OVRD_OUT_3`.
- Clocking and PLL controls: lane `MPLL_DISABLE`, lane coarse tune registers, supervisor `MPLLA/MPLLB_*_CLK_OVRD_IN`, `MPLLA_OVRD_IN_*`, SSC peak/stepsize registers, fractional-N quotient/remainder/denominator, and the start of `MPLLA_CP_OVRD_IN`.

## Control Flow

There is no executable control flow in this chunk. The file acts as a declarative hardware ABI: macro names encode register and field identity, while numeric literals encode bit positions and masks.

The logical flow is generated order:

1. Complete the visible tail of lane0 RX override definitions.
2. Emit lane0 remaining RX, DCC, firmware, and mode fields.
3. Emit full repeated register-field maps for lane1, lane2, lane3, and generic laneX.
4. Transition to supervisor-level `SUPX` clock/PLL field definitions.

Consumers impose control flow when they choose which lane or supervisor register to program. The per-lane repetition means driver code can apply the same field programming sequence to multiple physical lanes by selecting the corresponding lane register address and these field constants.

## State

The chunk defines no mutable software state. It models hardware state fields:

- One-bit enable, override-enable, done, init, and status flags.
- Multi-bit tuning fields for CTLE, DFE taps, VGA, attenuation, phase adjust, calibration codes, clock dividers, PLL multipliers, SSC peak/stepsize values, and fractional-N components.
- Reserved bit ranges, explicitly masked as `RESERVED_*`, which document unused or inaccessible bits in 16-bit register fields.

Most masks are within `0x0000ffffL`, indicating 16-bit register payloads or 16-bit accessible slices, despite being represented as C long integer constants. Some fields span the full 16 bits, such as `*_data_MASK`, `ADPT_CTL_*__VAL_MASK`, SSC low words, and fractional-N words.

## Dependencies

Direct dependencies are only the C preprocessor and the code generator conventions used for AMD ASIC register headers. The chunk depends on adjacent parts of the same header for complete register coverage and on companion files for register addresses. In AMDGPU register access code, these macros typically pair with:

- Register offset definitions from a matching `dpcs_4_2_0_offset.h` or similar generated header.
- Bitfield helper macros or inline functions that apply mask and shift constants.
- DisplayPort/HDMI link-training, PHY, clock, calibration, and diagnostics code that knows the valid hardware programming sequences.

No local include relationship is visible in the chunk itself because it is a middle slice of a large header.

## Risks

- The chunk starts and ends in the middle of register blocks. Any per-file merger must reconcile this chunk with neighboring chunks to avoid treating partial blocks as complete APIs.
- The constants are hardware ABI values. A single wrong shift or mask changes hardware programming behavior, which can break display link bring-up, signal detection, PLL configuration, or calibration.
- The lane0, lane1, lane2, lane3, and laneX groups are repetitive. Manual edits are high risk because copy/paste or search/replace errors can silently desynchronize one lane from the others.
- Reserved masks are part of the contract. Driver code should preserve reserved bits during writes unless the hardware specification says otherwise.
- Some field names contain generator spelling such as `TRESH` and `SIGDEF`; consumers must use the generated spelling, not corrected English names.
- Multiword fields, such as SSC peak/stepsize and fractional-N quotient/remainder/denominator, require external ordering and range rules not present in this chunk.

## Unresolved Cross-Chunk References

- The first visible line is inside `DPCSSYS_CR2_RAWAONLANE0_DIG_RX_OVRD_OUT_1`; the comment header and earlier shift definitions for `RX_PMA_SQ_CTRL_TRESH_OVRD_VAL`, `RX_PMA_SQ_CTRL_TRESH_OVRD_EN`, and `RX_PMA_SQ_CTRL_RESP_OVRD_VAL` are in the previous chunk.
- The chunk ends after `DPCSSYS_CR2_SUPX_DIG_MPLLA_CP_OVRD_IN__MPLLA_CP_PROP_MASK`. The remaining masks for `MPLLA_CP_INT` and `RESERVED_15_14`, plus any following supervisor PLL fields, are in the next chunk.
- Register address macros are not visible here and must be resolved from the matching offset header or earlier/later parts of the generated ASIC register set.
- Valid programming sequences, reset defaults, hardware access width, and per-ASIC feature gating are not encoded in this shift/mask header and must be derived from driver call sites or hardware documentation.
