# Chunk Research: chunk_ba3761663566_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 72936-75430

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.3 shift/mask register header. It contains preprocessor constants for hardware register bitfields and comment labels for register groups. There are no functions, structs, enums, variables, include directives, conditional preprocessor blocks, or executable C statements in this line range.

The visible API surface is macro-only:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for that field.

The range contains 2,103 `#define` lines: 1,119 shift macros and 994 mask macros. It also contains 392 register comment labels. The mismatch between shifts and masks is expected for this slice because the range starts and ends inside register groups and because several generated `DATA` or full-width fields expose shifts without a visible matching mask in this header version.

## APIs And Data Defined

Major macro families visible in this chunk:

- Tail of `DPCSSYS_CR3_RAWLANE3_DIG_RX_CTL_UPCS_OCLA`: only the final masks for `DATA_EN`, `CLK_EN`, and reserved bits are visible. The comment label and corresponding shifts are before this range.
- `DPCSSYS_CR3_RAWLANE3_DIG_PCS_XF_*`: PCS/ATE override and observation fields for RAWLANE3. These cover RX override values/enables for rate, width, P-state, low-power detect, RX-to-TX parallel loopback, RX LOS/LFPS threshold controls, adaptation request/continuous controls, VCO/ref load overrides, RX valid override, TX override fields for P-state, rate, width, MPLL selection/enables, master MPLL state, TX async enables/data, DETRX request, voltage/current boost, beacon, and TX-to-RX serial loopback.
- `DPCSSYS_CR3_RAWAONLANE0_DIG_*` through `DPCSSYS_CR3_RAWAONLANE3_DIG_*`: four mechanically repeated always-on lane blocks, each with 82 visible register labels. These define per-lane AFE/DFE/RX/TX calibration and control bitfields.
- `DPCSSYS_CR3_RAWAONLANEX_DIG_*`: a generic or lane-indexed always-on lane block that mirrors the per-lane schema. This chunk contains the first 55 visible `RAWAONLANEX` register groups and ends inside its signal-detect calibration register.

The repeated `RAWAONLANE{0,1,2,3,X}` schema includes:

- AFE and DFE offset/readback style fields: ATT/CTLE IDAC offsets, DFE summer/phase/data/bypass/error offsets, even/odd reference levels, phase-adjust linear/map values, and RX IQ phase adjustment.
- RX adaptation outputs and status: IQ, ATT, VGA, CTLE, DFE tap 1-5 adaptation values, adaptation figure of merit, adaptation done, slicer control, and lane common-calibration MPLL/RCAL status.
- Fast-path and calibration controls: `FAST_FLAGS`, `FAST_FLAGS_2`, initialization power-up done, ADPT control registers 0-7, MPLL disable, MPLL bandgap control, RX signal-detect calibration/configuration, RX VREF generator enable, RX DCC calibration codes, TX DCC bank address/data/continuous mode, and TX DCC config.
- Signal-detect and PMA override interfaces: RX LOS mask count, RX signal-detect filter control, stats, RX override outputs for PMA squelch, VREF generator, term enable, signal-detect LF/HF enables, signal-detect output override/input mirrors, and calibrated HF/LF signal-detect code values.
- Firmware and mode configuration: firmware MM/adaptation/calibration config fields, lane transceiver mode override/input fields, and TX/RX disable override fields.

## Control Flow

There is no runtime control flow in this chunk. The visible preprocessor content is unconditional: no `#if`, `#ifdef`, `#else`, `#endif`, `#include`, or `#undef` appears in the requested lines.

The only ordering is the generated register-map order. Register comment labels are normally followed by all `_SHIFT` definitions for that register and then by `_MASK` definitions. Consumer code supplies all behavior by combining these field macros with the corresponding DPCS 4.2.3 offset macros and AMDGPU/DC register-access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not access MMIO, allocate memory, poll hardware, lock, or mutate driver data.

The macros indirectly describe how AMDGPU display/PHY code reads and writes DPCS CR3 lane hardware:

- PCS/ATE override fields can force lane rate, width, P-state, low-power behavior, loopback paths, TX async signals, MPLL state, and RX-valid reporting.
- Always-on lane adaptation fields expose the results or configured values for analog front-end, CTLE, VGA, IQ, DFE, phase, and reference-level tuning.
- Fast flags and calibration controls can skip or accelerate RX startup, continuous adaptation, RX/TX DCC, VREF, VPHUD, signal-detect, VCO, and related calibration flows.
- Signal-detect fields configure thresholds, filters, calibration codes, override values, and status bits used by link bring-up and lane detect logic.
- Firmware configuration fields provide packed control words for firmware-managed MM, adaptation, and calibration behavior.

Because these are numeric bit positions and masks, an incorrect macro can compile cleanly while causing silent hardware misprogramming at runtime.

## Dependencies

Visible and inferred dependencies:

- Matching register offset/address macros live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, using names such as `ixDPCSSYS_CR3_RAWAONLANE0_DIG_AFE_ATT_IDAC_OFST`.
- Runtime use depends on AMDGPU/DC register helpers that combine offset macros, `_MASK` macros, and `__SHIFT` macros for field set/get/update operations.
- Semantic correctness depends on the AMD hardware register database or generator that emitted this header. This chunk alone cannot validate whether a field is write-only, read-only, write-one-to-clear, sticky, latched, or side-effecting.
- The macro namespace is global after inclusion. Consumers must avoid mixing incompatible ASIC shift/mask headers with colliding register-field macro names.
- The `RAWAONLANE0` through `RAWAONLANE3` blocks are repeated instance schemas. Consumers must pair the selected lane's field macros with the matching lane offset; this header does not provide a typed or indexed abstraction.
- The `RAWAONLANEX` family appears to be a generic lane or broadcast/indexed schema, but the exact runtime addressing model is not defined in this chunk.

## Risks And Invariants

- Boundary risk: line 72936 starts in the middle of `DPCSSYS_CR3_RAWLANE3_DIG_RX_CTL_UPCS_OCLA`; only its final masks are visible here. Earlier shifts and masks for that register are outside the chunk.
- Boundary risk: line 75430 ends inside `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_SIGDET_CAL`; only three shift macros are visible for that register, while remaining shifts/masks continue in the next chunk.
- Shift/mask pairs must stay synchronized. A correct-looking field name with a wrong bit position or mask would corrupt the intended hardware field without a compiler diagnostic.
- Many override registers use value plus enable pairs, such as `*_OVRD_VAL` and `*_OVRD_EN`. Enabling an override with a stale value, or setting a value without its enable bit, can leave the lane in an unintended state.
- Calibration and fast/skip bits affect link bring-up quality and stability. Misusing `FAST_FLAGS`, `FAST_FLAGS_2`, DCC code registers, VREF, signal-detect, or DFE/CTLE/VGA adaptation fields can break training or degrade signal integrity.
- Several registers include reserved high-bit masks. Consumers should use named masks and preserve reserved bits during read-modify-write operations.
- Some simple `DATA` fields expose only a shift in this generated header slice, especially in packed firmware/config or raw value registers. Consumer code must not infer a mask unless the matching macro is actually present or provided by another generated convention.
- Repeated lane schemas are high risk for copy/paste mistakes. Lane index, offset macro, and field macro prefixes must agree across `RAWAONLANE0`, `RAWAONLANE1`, `RAWAONLANE2`, `RAWAONLANE3`, and any `RAWAONLANEX` usage.
- Masks use `L` integer suffixes and many fields are 16-bit-wide register slices. Consumer code should combine them with appropriate unsigned register-width types.

## Unresolved Cross-Chunk References

- The file-level license, include guard, earlier DPCS register families, and the beginning of `DPCSSYS_CR3_RAWLANE3_DIG_RX_CTL_UPCS_OCLA` are outside this chunk.
- The matching DPCS 4.2.3 offset macros are outside this chunk in the offset header.
- Earlier RAWLANE3 PCS/RX/TX register groups precede this slice, so this report does not reconstruct the full RAWLANE3 map.
- The continuation of `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_SIGDET_CAL` and the rest of the `RAWAONLANEX` always-on lane schema follow this line range.
- Runtime sequencing for ATE/PCS overrides, firmware config words, calibration fast paths, signal-detect programming, DCC/VREF tuning, and link-training side effects is defined by consumer C code or hardware documentation, not by this header chunk.
