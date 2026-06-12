# Chunk Research: chunk_ea2fee33f021_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 38173-40609

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header slice. It contains only C preprocessor definitions for bitfield shifts and masks under `DPCSSYS_CR1_*` register names. There are no functions, structs, enums, inline helpers, executable statements, or direct MMIO offsets in this range.

The requested range starts in the middle of `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_OVRD_OUT_3`: lines 38173-38177 contain only the final visible mask definitions for that register, while its comment, shift definitions, and first two masks are before the chunk. The range ends in the middle of `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4`: lines 40598-40609 include all shifts and five masks, while the `ctr_rc_fiter` and reserved masks follow after the chunk.

Within the requested range there are 2,087 `#define` entries and 350 register-comment markers. The visible definitions split into 1,042 `__SHIFT` macros and 1,045 `_MASK` macros; the imbalance is caused by the chunk boundaries cutting through two register groups.

## APIs And Register Contracts

The exported API is a set of generated macros with the forms:

- `DPCSSYS_CR1_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR1_<REGISTER>__<FIELD>_MASK`

These macros are the field-level hardware contract for DPCS Control Register 1 (`CR1`) blocks. Driver code that includes this header uses a mask and shift pair to extract fields from register values or to encode values before writing registers through AMDGPU/DC register helpers.

The first visible block is the tail of `RAWAONLANE1` digital lane definitions. It covers signal-detect calibration and override fields, HF/LF signal-detect tuning codes, VREF generator enable/calibration, RX DCC calibration code registers for ICM/IDF/QCM/QDF code sets 0 and 1, TX DCC bank address/data/control/configuration, MPLL background control, signal-detect output override/status fields, firmware configuration fields, lane transceiver mode override/status fields, and RX signal-detect filter configuration.

The chunk then contains full repeated digital register layouts for `DPCSSYS_CR1_RAWAONLANE2`, `DPCSSYS_CR1_RAWAONLANE3`, and `DPCSSYS_CR1_RAWAONLANEX`. These groups define fields for:

- RX analog front-end and CTLE IDAC offsets.
- RX adaptation outputs for IQ, ATT, VGA, CTLE, DFE taps 1-5, adaptation figure-of-merit, and adaptation completion.
- DFE reference, phase, data, bypass, and error VDAC offset fields for even and odd paths.
- RX phase-adjust linear/map values and IQ phase adjust.
- MPLLA/MPLLB coarse tune values and lane MPLL disable/status bits.
- Initial power-up done bits and common calibration status bits for MPLL and RCAL.
- Fast-mode flags for RX startup calibration, RX adaptation, AFE/DFE/bypass/reference/IQ calibration, SUP handling, TX common mode, RX detection, power-up, VCO wait/calibration, continuous calibration/adaptation, TX common-mode transition, TX DCC, PLL calibration, and RX signal detection.
- Slicer control fields, eight generic adaptation-control registers, TX/RX override input fields, RX LOS mask control, RX signal-detect filter control, lane status bits, RX override output registers, signal-detect output override/status registers, firmware configuration words, lane transceiver mode control/status, RX signal-detect calibration/configuration, RX/TX DCC controls, and TX DCC configuration.

`RAWAONLANEX` repeats the `RAWAONLANE2`/`RAWAONLANE3` field layout with an `LANEX` prefix. From this chunk alone, `LANEX` appears to be a generic or broadcast lane register namespace, but its exact addressing semantics require the companion offset header and runtime register tables.

The `DPCSSYS_CR1_SUPX_DIG_*` portion defines supervisor digital register fields. It includes ID code words, reference-clock override inputs, MPLLA/MPLLB divided and HDMI clock override controls, MPLLA/MPLLB override inputs for enable/divider/VCO/calibration/fractional-N/SSC/quotient/remainder/denominator programming, charge-pump override and gear-shift fields, supervisor and prescaler override controls, override output/status fields, level override inputs, MPLLA/MPLLB ASIC input mirrors, divided/HDMI clock ASIC input mirrors, general ASIC input fields, level and bandgap ASIC inputs, and MPLLA/MPLLB charge-pump ASIC input fields.

The final visible `DPCSSYS_CR1_SUPX_ANA_*` portion defines supervisor analog controls. It covers prescaler control, RTUNE control, bandgap/reference selection (`BG1`, `BG2`, `BG3`), analog test/power-measure switch selection, and the start of MPLLA analog control registers: `MPLLA_MISC1`, `MPLLA_MISC2`, `MPLLA_OVRD`, `MPLLA_ATB1-3`, and `MPLLA_CTR1-4`.

## Control Flow

There is no runtime control flow in this chunk. The file is declarative:

- Comment lines mark register groups.
- Each group lists shift constants followed by matching mask constants.
- Lane groups are generator-repeated with different prefixes.
- MPLLA and MPLLB supervisor digital blocks use parallel field layouts where applicable.

Runtime sequencing is entirely outside this header. External driver code decides when to program lane power-up, RX adaptation, signal detection, PLL/MPLL configuration, fractional-N/SSC fields, DCC calibration, supervisor reference clocks, analog bandgap controls, and status polling. This header only supplies the bit positions used by that code.

## State And Data Effects

This chunk allocates no storage and mutates no state by itself. Its effect is indirect: when included by driver code, the macros determine which bits are read, written, cleared, or tested in DPCS hardware registers.

The visible field families govern hardware state for per-lane receiver calibration, adaptation, signal detect, VREF generation, RX/TX DCC, PLL/MPLL tuning, firmware-programmable configuration words, lane transceiver mode selection, reference clocks, HDMI/divided clock paths, fractional-N and spread-spectrum clocking controls, supervisor override routing, prescaler behavior, bandgap/reference selection, analog test-bus measurement, and MPLLA analog tuning.

Several fields are status or handshake fields rather than plain configuration values. Examples include `INIT_PWRUP_DONE`, `PH2_PWRUP_DONE`, `LANE_CMNCAL_MPLL_INIT`, `LANE_CMNCAL_MPLL_DONE`, `LANE_CMNCAL_RCAL_INIT`, `LANE_CMNCAL_RCAL_DONE`, `RX_ADAPT_DONE`, signal-detect output input fields, `STAGGERED_MODE`, `TX_CM_DONE`, `RXDET_STATUS`, and override-output bits. Callers must preserve the register-specific read/write semantics from hardware documentation and surrounding driver code; this header does not encode whether a bit is read-only, write-one-to-clear, latched, or side-effecting.

## Dependencies

This chunk depends on the file-level include guard and generated-header context that appear before line 38173.

Consumers need the companion DPCS 4.2.0 offset/base-index definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, because this `*_sh_mask.h` file supplies field positions but not MMIO addresses.

Driver code also depends on AMDGPU/DC register access helpers and generated register tables that pair these field macros with matching offset macros. The C preprocessor provides no type checking: a `RAWAONLANE3` mask can compile even if accidentally combined with a `RAWAONLANE2` or `SUPX` offset.

Most masks in this slice describe 16-bit register fields and use the `L` suffix. Callers should still use the existing unsigned register-sized helper types and avoid signed arithmetic assumptions, especially when combining fields or when adjacent chunks contain wider masks.

Hardware reset values, access permissions, timing requirements, required programming order, and side effects are not represented here. Those dependencies live in the DPCS hardware specification and in the AMDGPU/DC code that sequences link, lane, PLL, and analog initialization.

## Risks And Edge Cases

Boundary risk is explicit. The chunk starts after part of `RAWAONLANE1_DIG_RX_OVRD_OUT_3`; a local parser that expects each register group to contain both shifts and masks will see only five trailing masks for that first register. The chunk ends before the final two masks for `SUPX_ANA_MPLLA_CTR4`; local validation of that register is incomplete without the following lines.

Generated-header drift is high impact. A wrong shift or mask compiles cleanly but can program the wrong DPCS hardware bit, which may break RX adaptation, signal detection, PLL lock, clock generation, calibration, or analog reference behavior.

The lane blocks are highly repetitive. Prefix mistakes among `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX` are easy to miss in review, and a stale generated block could silently bind a correct-looking field layout to the wrong register address.

Override registers pair value bits with enable bits throughout the chunk. Writing a value without the matching override-enable bit may have no effect; setting an enable bit with the wrong value can force hardware away from its automatic lane, clock, PLL, or signal-detect control path.

The fast flag registers expose shortcuts for calibration/adaptation/power-up paths. Misprogramming these fields can change hardware sequencing and timing assumptions rather than merely changing a static configuration value.

Analog and PLL fields are especially sensitive. Fractional-N, SSC, charge-pump, bandgap/reference, prescaler, RTUNE, and MPLLA analog control masks may need strict value ranges and programming order that this header cannot express.

Reserved and `NC*` fields are still exposed as masks. Generic read-modify-write code should preserve reserved bits unless the hardware programming guide explicitly says otherwise.

## Unresolved Cross-Chunk References

The preceding chunk contains the comment, shift definitions, and first two masks for `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_OVRD_OUT_3`, plus earlier `RAWAONLANE1` digital lane context.

The following chunk contains the remaining `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR4` masks, begins `DPCSSYS_CR1_SUPX_ANA_MPLLA_CTR5`, and likely continues the MPLLA reserved/DLL and MPLLB analog register families.

Register offsets and base-index definitions are outside this chunk, so this report cannot confirm whether `RAWAONLANEX` is broadcast, indexed, or another generated alias, nor can it verify exact MMIO pairing for each visible register prefix.

Runtime users are outside this header. This chunk alone cannot determine which generated fields are actively used by the Linux AMDGPU/DC DPCS programming paths and which are emitted for completeness.

Whole-file synthesis should reconcile the repeated lane layouts across `RAWAONLANE1`, `RAWAONLANE2`, `RAWAONLANE3`, `RAWAONLANEX`, and adjacent chunks to identify any intentional per-lane differences versus generator repetition.
