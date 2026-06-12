# Chunk Research: chunk_14778caa12fa_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 118214-120790

## Scope

This chunk is a generated-style AMD DPCS 4.2.3 register shift-mask header region. It contains only preprocessor `#define` constants for bit-field shift positions; there are no C functions, structs, runtime branches, or direct register accesses in the chunk. The visible definitions all use the `C20_PHY_CR1_...__...__SHIFT` naming convention and provide hexadecimal bit offsets, mostly within 16-bit PHY control/status registers.

The range contains 2,115 `__SHIFT` macro definitions. It begins inside the supervisor/common PHY analog MPLLB register block, covers RAW common digital and lane0 TX/RX register fields, then enters lane1 TX register fields and stops in the middle of lane1 TX analog DCC calibration definitions.

## APIs And Macro Surface

- `C20_PHY_CR1_SUP_DIG_ANA_XF_MPLLB_ANA_CREG01` through `CREG07`, plus `CREG0_OVRD` and `CREG1_OVRD`, define MPLLB analog control, override, calibration, clock, reset, PLL, VREG, SPO, PFD, DLL/DSQ, and test/ATB bit positions.
- `C20_PHY_CR1_RAWCMN_DIG_*` defines CR1 common digital controls and status: PHY function reset, CREG clock gating, MPLLA/MPLLB init calibration and SSC overrides, MPLL off/force-on timing, ATE ALU control/data/flags/accumulator, firmware power-up/config status, static config status, common calibration status, async MPLL clock overrides, recalibration bank overrides, fractional-update controls, CTLE offset config, CREG access selection, context restore selection, and debug registers.
- `C20_PHY_CR1_RAWCMN_DIG_AON_*` defines always-on common state: SRAM power-gate and override signals, MPLLA/MPLLB tune banks and tune-done status, recalibration state, supervisor input/output override mirrors, PMA recalibration bank selection, common calibration and RTUNE status, RTUNE values for indexes 0-7, SRAM control/status, firmware/raw version fields, SRAM metadata/record offsets, APB configuration, supervisor status, and MPLL context-restore control.
- `C20_PHY_CR1_LANE0_DIG_ASIC_*` defines lane0 ASIC-facing lane, TX, and RX override/input/output fields. These include clock and reset gating, power-state request/acknowledge, PLL clock selection, data-rate/reference selection, RX detect, signal-detect, VCO and EQ override groups, and miscellaneous override enables.
- `C20_PHY_CR1_LANE0_DIG_TX_*` defines lane0 TX power control, timing, status, DCC, statistics, clock alignment, LBERT, FIFO, analog transmit override/status, TX analog CREG, and TX DCC/equalization fields.
- `C20_PHY_CR1_LANE0_DIG_RX_*` defines lane0 RX power control, VCO calibration, LBERT, CDR/DPLL, adaptation control, DFE/slicer/DCC offsets, fast flags, SSM, RX statistics and match controls, IQC, analog RX override/power/VCO/calibration/DAC/scope/slicer/IQ/loopback/update/term-code/status fields, and RX analog CREG fields.
- `C20_PHY_CR1_LANE1_DIG_ASIC_*` and `C20_PHY_CR1_LANE1_DIG_TX_*` begin the lane1 counterpart for ASIC lane/TX and TX power/stat/clock-align/LBERT/FIFO/analog override/DCC definitions. The lane1 RX section is not visible in this chunk.

These macros are a compile-time API for other driver code that builds field values by shifting raw values into register bit positions, or that pairs these shift constants with mask constants in adjacent parts of the same header. This chunk itself provides the shift offsets only.

## Control Flow

There is no executable control flow. The effective "flow" is declarative register layout order:

1. Supervisor common analog MPLLB fields.
2. RAW common digital control/status/context/AON fields.
3. Lane0 ASIC TX/RX interface fields.
4. Lane0 TX digital and analog-control fields.
5. Lane0 RX digital and analog-control fields.
6. Lane1 ASIC TX interface fields.
7. Lane1 TX digital and analog-control fields, ending mid-DCC-calibration group.

The register groups are ordered as contiguous hardware register descriptions. Consumers determine sequencing externally, likely through register programming tables or helper macros elsewhere in the AMDGPU display/PHY code.

## State Represented

- Common PHY state: reset, clock gating, CREG access, firmware/static config completion, common calibration completion, MPLL recalibration selection/force/skip controls, fractional update behavior, and context restore selection.
- MPLLA/MPLLB always-on state: tune-bank values, current tune values, in-recalibration bits, tune-done bits, recalibration bank selection, and RTUNE measured values.
- SRAM and firmware state: AON SRAM isolation/power-gating overrides, SRAM init/done/error signals, EOF/BOC/record-address metadata, firmware versions, raw version, and APB handshaking.
- Lane0 TX state: power-state recipes for P0/P0S/P1/P2, power-up timing, TX clock/align controls, TX DCC calibration/status, statistics counters, LBERT pattern generation, FIFO bypass/start pointer, analog clock/reset/serial/data/refgen/VCM/VREG/RXDET/VBOOST/term-code controls, TX equalization status and override fields, and TX analog CREG fields.
- Lane0 RX state: power-state recipes, RX clock/data/squelch/ready state, VCO calibration control/status, CDR and DPLL frequency bounds, adaptation and DFE/slicer settings, RX statistics match/count controls, IQC configuration/status, analog RX controls for equalization, power, signal-detect calibration, VCO, DAC, AFE, scope, slicers, IQ/IQC, loopback, DFE sample selection, term-code, status outputs, and RX analog CREG fields.
- Lane1 partial TX state: lane/ASIC TX override/input/output groups, TX power-state recipes and timing, TX status/statistics/clock alignment/LBERT/FIFO, analog TX override outputs, term-code, and the start of TX analog DCC calibration fields.

Most fields are individual enable, override-enable, reset, status, or reserved positions. Multi-bit fields are represented by a starting shift only, with width inferred from the corresponding mask macro or reserved range outside this chunk's visible data.

## Dependencies

- Depends on the rest of `dpcs_4_2_3_sh_mask.h` for adjacent field definitions and likely matching `__MASK` constants. This chunk alone does not expose field widths except where reserved-field names imply a range.
- Depends on ASIC register address headers and AMDGPU register helper macros elsewhere in the tree to map these shift constants to actual MMIO or indirect PHY register accesses.
- Naming suggests generated hardware-register data for C20 PHY CR1, so correctness depends on the upstream hardware register database rather than local handwritten logic.
- Lane0 and lane1 definitions are structurally duplicated. Consumers may use lane-specific macro names directly rather than deriving lane offsets dynamically.

## Risks

- Off-by-one or stale shift values would silently corrupt hardware programming because these macros are raw bit positions used by register field packing.
- Reserved fields are defined like normal fields. Accidental writes through reserved masks/fields could set undocumented bits unless consumers intentionally preserve/reset them.
- Several fields are override enables paired with override values. Setting one without the other, or using a value field where an override-enable field is required, can leave firmware/hardware state machines in unexpected states.
- The chunk mixes read/status-style fields (`*_STATUS`, `*_DONE`, `*_STATE`, counter values) and write/control-style fields (`*_OVRD`, `*_CTL`, `*_EN`, reset controls) with identical macro form. Callers need register access semantics from address/register documentation, not from these names alone.
- The line range boundary cuts through logical register groups. Any analysis or generation that treats this chunk as complete would miss the preceding MPLLB CREG00 fields and following lane1 TX analog DCC/equalization fields.
- Field widths cannot be reliably inferred from `__SHIFT` values alone. Consumers need corresponding masks or register specs for multi-bit values such as data rates, timing values, counters, tune banks, EQ/DFE settings, and status FSM states.

## Unresolved Cross-Chunk References

- The MPLLB analog block starts before this chunk. `C20_PHY_CR1_SUP_DIG_ANA_XF_MPLLB_ANA_CREG00` immediately precedes line 118214 and is required for a complete MPLLB analog CREG summary.
- This chunk ends at `C20_PHY_CR1_LANE1_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN__VAL__SHIFT`; the matching reserved field and subsequent lane1 TX DCC calibration/equalization/status/CREG definitions continue after line 120790.
- Lane1 RX definitions are not visible here. They likely mirror lane0 RX groups later in the file, but this chunk only proves lane1 ASIC/TX and early TX analog coverage.
- Matching mask definitions, register offsets, and any helper macros that compose `(value << SHIFT) & MASK` are outside this line range.
- Runtime users of these macros are not visible in this header slice; cross-reference to AMDGPU DPCS/PHY programming code is required to identify which fields are actively used versus generated but unused.
