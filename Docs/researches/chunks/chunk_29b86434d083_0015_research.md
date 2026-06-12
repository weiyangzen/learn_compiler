# Chunk Research: chunk_29b86434d083_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 34174-36583

## Scope

This chunk is a generated AMD DPCS 3.1.4 shift/mask header section for `DPCSSYS_CR2` register fields. It contains only preprocessor constants: paired `__SHIFT` and `_MASK` macros grouped by register comments. There are no C functions, structs, executable statements, local variables, or runtime branches in this slice.

The range starts inside the CR2 supervisor/MPLL register block at `DPCSSYS_CR2_SUP_DIG_MPLLA_OVRD_IN_5` and ends inside the lane 1 RX VCO calibration register `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1`. Because both boundaries are chunk boundaries rather than semantic file boundaries, adjacent chunks are needed for the complete surrounding register family.

## API Surface

The exported API is the macro namespace itself. Each register field is represented as:

- `DPCSSYS_CR2_<register>__<field>__SHIFT`, the bit offset used when packing or extracting the field.
- `DPCSSYS_CR2_<register>__<field>_MASK`, the bit mask for the same field.

The chunk covers these major macro families:

- CR2 supervisor digital MPLL A/B controls: fractional numerator/denominator pieces, charge pump proportional/integral controls, gear-shift charge-pump override bits, PLL enable/divider/VCO/standby/calibration fields, spread-spectrum clocking peak and step size fields.
- CR2 supervisor override, prescaler, bandgap, RTUNE, and analog-status fields: prescaler and reference clock divider controls, RTUNE request/acknowledge and calibration code fields, bandgap and reference clock power-up timing, MPLL analog override outputs, and PMIX override fields.
- CR2 lane 0 digital/analog TX/RX fields: lane override input/output fields, TX ASIC input and override fields, TX power-state controls for P0/P0S/P1/P2, TX power-up timers, DCC DAC control/range/select/ack/address fields, TX clock alignment, LBERT controls, RX statistic match/count/control fields, analog TX override/equalization/status fields, and low-level analog TX measurement/power/reserved fields.
- CR2 lane 1 digital/analog TX/RX fields: lane, TX, and RX ASIC input/output fields; RX EQ and CDR/VCO ASIC controls; TX override and OCLA fields; TX power-state and timing controls; DCC DAC controls; TX clock alignment and LBERT controls; RX power-state P0/P0S/P1/P2 controls; RX power-up timing; and the beginning of RX VCO calibration controls.

Most masks in this slice are 16-bit values with an `L` suffix, matching the DPCS indirect register width used by this generated header section.

## Control Flow

There is no direct control flow. The macros are consumed at compile time by AMD display driver code that builds register shift/mask tables and by register helper macros that later perform MMIO or indirect register bitfield operations.

Observed include path:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes both `dpcs_3_1_4_offset.h` and this `dpcs_3_1_4_sh_mask.h`.
- That resource file instantiates `le_shift` and `le_mask` using `DPCS_DCN31_MASK_SH_LIST(__SHIFT)` and `DPCS_DCN31_MASK_SH_LIST(_MASK)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h` defines the higher-level `DPCS_DCN31_MASK_SH_LIST` field list used by DCN 3.1 link encoder resources.

The CR2 macros in this chunk are lower-level generated register-field constants. Some of the hardware concepts map to higher-level RDPCSTX field names used by link encoder code, but this chunk itself does not define the table construction macros or the register access helpers.

## State and Data Model

The state represented here is hardware register state, not software-owned mutable state. The macros describe how individual bits within CR2 DPCS supervisor and lane registers are encoded:

- Enable/state fields gate PLLs, analog blocks, TX/RX clocks, data paths, calibration logic, and override paths.
- Timing fields encode power-up, stable-clock, calibration, RX AFE/VREG/clock/CDR/DESER, and TX power sequencing delays.
- Fractional PLL and SSC fields encode MPLLB and partial MPLLA clocking parameters.
- Override-enable fields pair with override-value fields throughout the supervisor, lane, TX, RX, and analog blocks.
- Reserved fields are explicitly named and masked, which preserves the generated register layout but also makes accidental writes to reserved bits possible if callers do not mask values carefully.

## Dependencies

Direct dependencies visible from this chunk are minimal:

- It depends on the file-level include guard `_dpcs_3_1_4_SH_MASK_HEADER` opened earlier in the same header.
- It is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`, which supplies register addresses such as `ixDPCSSYS_CR2_*`; this chunk supplies only bit positions and masks.
- It is selected by DCN 3.1.4 resource code through `dcn314_resource.c`; later ASIC headers contain similar CR2 field definitions with the same naming pattern.
- Runtime access depends on AMD display register helper macros and link encoder resource structures outside this chunk.

There are no library, kernel subsystem, allocation, locking, or error-handling dependencies inside the macro slice itself.

## Risks

- Generated-header drift is the main risk: if a mask or shift does not match the ASIC register specification, all consumers using that field will read or write the wrong hardware bits.
- Many registers contain value/enable pairs. A caller that sets an override value without the corresponding override-enable bit, or enables override with stale value bits, can misconfigure PLL, TX/RX, RTUNE, or analog behavior.
- Reserved masks are present as normal exported constants. Callers must avoid writing arbitrary packed values that include reserved bits unless hardware documentation explicitly permits it.
- The line range ends mid-register for `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1`, so a report or tool that treats this chunk alone as complete would miss the remaining fields and masks for that register.
- Lane 0 and lane 1 sections are repetitive but not identical; copy/paste assumptions across lanes could miss lane-specific RX fields that appear for lane 1 in this range.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the beginning of the CR2 supervisor MPLLA block before `DPCSSYS_CR2_SUP_DIG_MPLLA_OVRD_IN_5`.
- The following chunk is needed to complete `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1` and the rest of lane 1 RX VCO calibration/status definitions.
- Whole-file context is needed to determine all CR0/CR1/CR2/other address-block coverage and to correlate every `_MASK` macro with its paired `ix...` offset macro.
- Consumer-level semantics require cross-referencing AMD display link encoder code and the generated offset header; this chunk alone only defines bit encodings.
