# Chunk Research: chunk_2f4fcc8ab9b4_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h`
Line range: 1-3029

## Scope and Purpose

This chunk is the opening portion of the DCE 11.0 register-address header. It starts with the AMD copyright/license block and the `DCE_11_0_D_H` include guard, then exports preprocessor constants mapping display-engine register symbolic names to MMIO/register indices. The content is data-definition only: there are no C types, functions, inline helpers, expressions with side effects, or control-flow constructs.

The register names use two major prefixes:

- `mm...` for memory-mapped display register offsets used by AMDGPU register access macros.
- `ix...` for indexed debug/register selector values, visible here for DMIF, IDDCCIF, and DCIO debug paths.

Within lines 1-3029 there are 3004 `#define` entries. The dominant families are CRTC timing/status aliases, DCP/graphics/color/cursor aliases, DCIO/UNIPHY/DCRX/DPHY physical interface reserves, DCCG clocking registers, performance counters, DMIF/DVMM/MCIF/DCI memory-interface registers, and backlight/ABM controls.

## API Surface

This header's API is a compile-time macro namespace. Consumers include it to address DCE 11.0 hardware blocks by symbolic register name rather than by literal numeric offset. The chunk exposes:

- Power-gating and display front-end power-management registers near the start: `mmPIPE0_PG_CONFIG`, `mmPIPE*_PG_ENABLE`, `mmDCFEV0_PG_*`, `mmDCPG_INTERRUPT_*`, and `mmDC_PGFSM_*`.
- Backlight and adaptive backlight management registers: `mmBL1_PWM_*`, `mmDC_ABM1_*`, and ABM debug registers.
- Full CRTC0-CRTC5 aliases for timing, sync, trigger, status, snapshot, update-lock, test-pattern, CRC, static-screen, stereo, master-update, blank/color, vertical interrupt, GSL, and debug registers. Generic `mmCRTC_*` names are paired with per-instance names such as `mmCRTC0_CRTC_H_TOTAL` through `mmCRTC5_CRTC_H_TOTAL`.
- DAC control/status and CRC registers.
- DC performance-monitor aliases from `mmPERFCOUNTER_*` and `mmPERFMON_*` to `mmDC_PERFMON0...mmDC_PERFMON11_*`.
- DCCG display clock generator controls: write-command delay, global timer, deep sleep DTO, gate-disable controls, CAC status, audio DTO registers, soft reset, test debug, CPLL macro reserves, and PLL macro reserve aliases for `DCCG_PLL0` through `DCCG_PLL2`.
- DMIF/DVMM/MCIF/DCI memory/display interface controls: address config, arbitration, VMID, urgent overrides, indexed debug registers, max requests, DVMM PTE and fault registers, MCIF memory controls, RBBMIF timeout/status, DCI power and clock controls, and per-pipe DMIF buffer controls.
- DCIO and board/link I/O registers: generic DC pads, UNIPHY link/channel crossbar controls, impedance calibration, DVO, LVTMA power sequencing, backlight PWM, GPU timer, DCIO clock/debug/reset/test controls, DC GPIO groups for DDC, sync, HPD, power sequencing, I2C pads, and pad strength.
- UNIPHY, DCRX, and DPHY macro-control reserved register ranges. These are large sequential constant blocks used to preserve address coverage for PHY macro register spaces even when the semantic bit fields are not named here.
- DCP/graphics pipe registers for DCP0-DCP5: `mmGRPH_*`, `mmINPUT_GAMMA_CONTROL`, flip/update/address/pitch/tiling/request/filter controls, viewport and prescale controls, alpha/key/color-matrix controls, gamma/degamma/gamut controls, cursor registers, LUT registers, DCP CRC registers, and the beginning of DCP-local DVMM PTE aliases.

## Addressing Patterns

The chunk repeatedly defines a generic register name at the base instance and then six pipe-specific aliases:

- CRTC instances use offsets `0x1bxx`, `0x1dxx`, `0x1fxx`, `0x41xx`, `0x43xx`, and `0x45xx` for CRTC0-CRTC5. Example: `mmCRTC_H_TOTAL` and `mmCRTC0_CRTC_H_TOTAL` are both `0x1b80`, while CRTC1-CRTC5 use the corresponding per-pipe offsets.
- DCP instances use offsets `0x1axx`, `0x1cxx`, `0x1exx`, `0x40xx`, `0x42xx`, and `0x44xx` for DCP0-DCP5. Example: `mmGRPH_ENABLE` and `mmDCP0_GRPH_ENABLE` are both `0x1a00`.
- Performance monitors span a less uniform set of base offsets: low indices around `0x170` and `0x364`, CRTC/DCP-adjacent ranges around `0x18c8`, `0x1b24`, `0x1d24`, `0x1f24`, `0x4124`, `0x4324`, `0x4524`, `0x4724`, and high blocks at `0x59a0` and `0x5f68`.
- UNIPHY reserved aliases cover multiple instances with regular strides: `DCIO_UNIPHY0` starts at `0x48c0`, later instances continue at `0x48e0`, `0x4900`, `0x4920`, `0x4940`, `0x4960`, `0x4980`, `0x49c0`, and `0x49e0`.
- DCRX and DPHY reserved ranges are sequential address runs beginning at `0x5a84` and `0x5d98`, respectively.

These alias patterns are a core part of the API contract: driver code can select either a block-generic name for the first instance or a fully qualified per-pipe/per-block name for an explicit hardware instance.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor control flow is limited to the include guard:

- `#ifndef DCE_11_0_D_H`
- `#define DCE_11_0_D_H`

The closing `#endif` is outside this chunk, near the end of the complete file. All operational behavior happens in downstream driver code that includes this file and writes/reads the defined register offsets.

## State Model

The only state represented here is hardware register address state:

- Each macro binds a symbolic register name to a numeric offset/index.
- Read/write behavior, reset values, bit layouts, and field masks are not defined here; those are expected in sibling generated headers, especially mask/shift headers for DCE 11.0.
- Per-instance aliases duplicate addresses intentionally. For example, a generic DCP or CRTC macro often equals the instance-0 macro.
- Reserved macro-control ranges expose addressable hardware slots without naming their semantic fields.

Because this is an address header, correctness depends on exact numeric values and stable names. A wrong constant can redirect a driver register access to a different hardware register.

## Dependencies and Integration

This chunk has no `#include` dependencies and does not depend on local types or functions. Its consumers depend on broader AMDGPU register-access infrastructure:

- AMDGPU/DC register read/write helpers use these `mm*` offsets when programming display hardware.
- Field-mask headers such as DCE 11.0 `_sh_mask` files are needed to interpret or update bit fields safely.
- ASIC register tables and generated offset headers for other display IP versions must remain consistent with this naming scheme so common driver code can use per-ASIC macro aliases.
- Indexed debug values such as `ixDMIF_DEBUG02_CORE0`, `ixIDDCCIF02_DBG_DCCIF_C`, and `ixDCIO_DEBUG*` are meaningful only with the corresponding indexed debug/data register access path.

## Risks and Edge Cases

- The file appears generated or mechanically derived from hardware register documentation. Manual edits risk breaking hardware access, especially where aliases intentionally share values.
- Generic names such as `mmCRTC_*`, `mmGRPH_*`, or `mmDC_LUT_*` refer to instance 0 in this chunk. Driver code must choose explicit instance macros or indexed access when operating on other pipes.
- Large reserved ranges (`PLL_MACRO_CNTL_RESERVED*`, `UNIPHY_MACRO_CNTL_RESERVED*`, `DCRX_PHY_MACRO_CNTL_RESERVED*`, `DPHY_MACRO_CNTL_RESERVED*`) provide little semantic guidance. Misuse requires external hardware documentation or matching mask headers.
- The chunk includes many adjacent numeric sequences. Off-by-one generation errors would be hard to spot in review but could affect display bring-up, clocking, memory arbitration, link training, cursor, gamma, or CRC behavior.
- Address spaces are not monotonic across the whole chunk. Some CRTC registers after CRC return to earlier offsets for 3D/GSL controls, and families switch among low MMIO, display-pipe, DCIO, and high PHY ranges.
- The `mmDCP*` and `mmCRTC*` alias sets assume the DCE 11.0 six-pipe layout. Reusing these macros on a different ASIC generation would be unsafe unless the compatibility layer guarantees identical addresses.

## Unresolved Cross-Chunk References

- The include guard closure is outside this line range.
- The DCP/DVMM alias series continues immediately after line 3029: this chunk ends at `mmDCP1_DVMM_PTE_CONTROL`, while `mmDCP2_DVMM_PTE_CONTROL` through later DCP/DVMM, DCP debug, graphics flip-rate, stereo, and additional plane/color registers continue in the next chunk.
- Field masks, shifts, reset values, and semantic bit definitions are not visible here and must be resolved from sibling register mask headers or later generated documentation.
- Downstream call sites that consume these constants are outside this header; this chunk alone cannot show which registers are actively used by the Linux AMDGPU display driver.
