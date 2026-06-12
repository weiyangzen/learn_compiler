# Chunk Research: chunk_2bbca6fe1078_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h`
Line range: 3030-6048

## Scope and Role

This chunk is the second of three chunks for the DCE 10.0 generated register-address header. It contains 3,019 C preprocessor `#define` entries and no executable functions, structs, enums, or inline helpers. Its role is to publish symbolic MMIO/register-index constants for AMD DCE 10.0 display blocks so driver code can use names such as `mmDIG_FE_CNTL`, `mmDP_LINK_CNTL`, `mmLB_DATA_FORMAT`, `mmSCL_COEF_RAM_SELECT`, and `mmVGA_RENDER_CONTROL` instead of numeric register offsets.

The visible range starts in the middle of the display controller pipeline (`DCP`) gamut-remap register group and ends immediately after two `BPHYC_DAC_*` DAC macro constants, just before the BPHYC PLL register group that begins in the next chunk. Most macros follow the ASIC register naming convention where an unqualified base name maps to block instance 0 and instance-qualified names map to other pipes, encoders, links, or display blocks.

## Visible APIs and Register Families

- DCP/gamut, cursor, LUT, CRC, graphics, overlay, rotation, and regamma address macros occupy lines 3030-3601. These include `mmDCP{0..5}_...` aliases over per-pipe DCP address spaces, with visible base offsets such as DCP0 `0x1a..`, DCP1 `0x1c..`, DCP2 `0x1e..`, DCP3 `0x40..`, DCP4 `0x42..`, and DCP5 `0x44..`.
- Digital encoder front-end macros occupy lines 3602-4323. Each DIG register has `mmDIG0_` through `mmDIG6_` instance forms over address ranges `0x4a..`, `0x4b..`, `0x4c..`, `0x4d..`, `0x4e..`, `0x4f..`, and `0x54..`. This group includes DIG front-end control, output CRC, HDMI, AFMT/audio packet, TMDS, LVDS, and DIG test-debug registers.
- DMCU and firmware/interrupt communication macros occupy lines 4324-4386. These cover microcontroller control/status, firmware address windows, RAM access, master/slave command registers, perfmon interrupt masks, and DPRX interrupt routing.
- DisplayPort link and AUX macros occupy lines 4387-4997. The DP link group exposes `mmDP{0..6}_...` forms for link control, pixel format, MSA/timing, CRC, debug, secondary packet, DPHY, and test-debug registers. The AUX portion exposes `mmAUX_*`, `mmDP_AUX{0..5}_*`, and `ixDP_AUX_DEBUG_*` indexed debug constants.
- DVO and framebuffer-compression macros occupy lines 4998-5045. DVO has enable/source/output/control/CRC/debug constants, while FBC has compression control, LUT, client region, debug CSR, status, and test-debug constants.
- Formatter macros occupy lines 5046-5217. The `mmFMT{0..5}_...` set covers clamp components, bit depth, dither, temporal/random seed, force-output, CRC, dynamic-expansion, debug, and indexed `ixFMT_DEBUG*` constants.
- Line-buffer, MVP, and vertical line-buffer macros occupy lines 5218-5533. The `mmLB{0..5}_...` group covers data format, memory size/control, vline/vblank status, black keyer, buffer urgency/status, debug, and test-debug registers. `mmMVP_*`, `mmLB*_MVP_*`, `mmLBV_*`, and `ixMVP_DEBUG_*` constants cover multi-view/AFR flip and vertical pipeline variants.
- Scaler macros occupy lines 5534-5802. The pipe-instanced `mmSCL{0..5}_...` group covers coefficient RAM, mode, taps, filter controls, scale ratios, viewport, overscan, mode-change detection, debug, and test-debug registers. The `mmSCLV_*` group is a non-instanced vertical/UNP-style scaler block at `0x4670`-`0x4695`.
- Color management and UNP macros occupy lines 5803-5924. Color management includes input/output CSC matrices A/B, prescale, denorm clamp, gamma-correction LUT/control/region registers, and color-manager debug controls. UNP covers graphics enable/control, luma/chroma surface addresses, pitch, offsets, view rectangle, update/in-use addresses, DFQ, interrupts, CRC, hardware rotation, debug, and test-debug registers.
- VGA legacy and BPHYC DAC macros occupy lines 5925-6048. These include VGA/SEQ/CRT/GRA/ATTR port-style MMIO aliases and indexed VGA register numbers (`ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`), higher-level VGA control/status/interrupt registers, and the two visible BPHYC DAC macro controls.

## Control Flow and Data Flow

There is no runtime control flow in this chunk. The only compile-time behavior is textual macro substitution by the C preprocessor. Driver call sites consume these constants through register access helpers such as `RREG32()` and `WREG32()`, sometimes adding a per-CRTC or per-block offset to an unqualified base constant.

The implicit data flow is an address-map pattern:

- Unqualified pipe-local names generally describe instance 0 and share the same numeric value as the `0`-qualified form, for example `mmLB_DATA_FORMAT` equals `mmLB0_LB_DATA_FORMAT`.
- Pipe/encoder/link instance suffixes encode fixed address strides or banks. DCP, FMT, LB, and SCL instances share `0x1a/0x1c/0x1e/0x40/0x42/0x44`-style regions; DIG and DP instances use `0x4a/0x4b/0x4c/0x4d/0x4e/0x4f/0x54`-style regions.
- Indexed-register constants with `ix` prefixes are not top-level MMIO offsets in the same way as `mm` constants. They name index values used through debug or legacy indexed register windows, such as `ixDP_AUX_DEBUG_A`, `ixFMT_DEBUG0`, `ixCRT00`, and `ixATTR10`.
- The chunk provides address constants only. Bitfields, masks, shifts, and enum values are expected in sibling generated headers such as `dce_10_0_sh_mask.h` and `dce_10_0_enum.h`.

## State and Invariants

- The header has no mutable state. Its "state" is the generated mapping from symbolic register names to numeric offsets for one ASIC generation.
- Instance aliases are an important invariant: base macros and their instance-0 forms must remain equal where the generator emits both. Changing only one alias would make code that uses a base register plus a runtime offset diverge from code that uses an explicit instance macro.
- Address-bank spacing is another invariant. Many AMD display drivers derive per-pipe access by adding CRTC offsets to base macros; those offsets depend on these generated constants having the expected pipe-instance layout.
- `mm` and `ix` prefixes must not be conflated. The same file mixes direct MMIO offsets, legacy VGA port/register-window aliases, and indexed debug register numbers.
- Some macro names are repeated conceptually across hardware generations in neighboring headers (`dce_8_0_d.h`, `dce_11_0_d.h`, `dce_11_2_d.h`), but the numeric values are generation-specific. Consumers include this exact header when targeting DCE 10.0/VI-era paths.

## Dependencies and Consumers

- This header depends only on the C preprocessor and its include guard `DCE_10_0_D_H`. It has no direct C type or function dependencies.
- Sibling generated headers provide related register metadata: `dce_10_0_sh_mask.h` for masks/shifts and `dce_10_0_enum.h` for enumerated field values.
- Visible repository consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v10_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/vi.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.c`, several GMC/virtualization files, PowerPlay SMU/BACO files, and DC display resource/hardware-sequencing files.
- Example visible call sites use `mmVGA_RENDER_CONTROL` for VGA gating and `mmLB_DATA_FORMAT + amdgpu_crtc->crtc_offset` for per-CRTC line-buffer programming. That usage relies on this header's unqualified base macros being compatible with runtime offset arithmetic.
- The constants represent hardware contract data. The authoritative dependency is the ASIC register database/generator that produced this header, not handwritten logic in this repository.

## Risks and Maintenance Notes

- A single wrong numeric literal can direct a read/write to the wrong display hardware register. Since the macros are compile-time constants and many names are similar, such errors may compile cleanly and fail only on affected ASICs or display configurations.
- The repeated instance pattern makes copy/paste or generator mistakes hard to spot manually. For example, DCP/DIG/DP/FMT/LB/SCL families contain hundreds of nearly identical lines where only instance number and high address byte differ.
- Code that adds runtime offsets to unqualified macros is sensitive to address-map consistency. If future generated headers switch to base-index plus offset-style definitions, older access patterns could silently become invalid.
- Legacy VGA and indexed debug constants in the same range are easy to misuse as normal MMIO offsets. Callers must know whether a constant is for direct register access, an indexed register selector, or an old VGA-style port alias.
- This chunk crosses several hardware domains with different addressing schemes. A broad include of this header exposes all names globally, so macro collisions with other ASIC-generation headers are possible if multiple generation headers are included in one translation unit without careful ordering.
- The BPHYC DAC group starts at the end of this chunk and continues with PLL definitions in the next chunk. Any automated analysis or merge must preserve that this chunk is only a partial BPHYC view.

## Unresolved Cross-Chunk References

- The previous chunk covers the file prologue and the first part of the DCE 10.0 address map through `mmDCP0_GAMUT_REMAP_C21_C22` at line 3029. This chunk begins at `mmDCP1_GAMUT_REMAP_C21_C22`, so the full DCP gamut-remap family must be reconstructed across chunks 1 and 2.
- The next chunk begins at line 6049 with BPHYC PLL register definitions such as `mmPLL_REF_DIV` and `mmBPHYC_PLL*_PLL_REF_DIV`. The two BPHYC DAC macros at lines 6047-6048 are only the leading edge of that physical-layer block.
- This chunk does not show the closing `#endif` for the include guard; that appears later in the file.
- Field-level meanings for the visible addresses are unresolved here and require cross-reference to `dce_10_0_sh_mask.h`, `dce_10_0_enum.h`, hardware documentation, and the driver code that reads/writes these macros.
- The per-file merged report should reconcile this chunk with chunks 1 and 3 to describe the whole register map, including families not visible here and any trailing physical-layer/register groups.
