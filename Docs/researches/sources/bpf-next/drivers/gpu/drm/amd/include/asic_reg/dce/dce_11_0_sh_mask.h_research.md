# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h/chunk-a64642964ecb-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h/chunk-a64642964ecb-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h/chunk-a64642964ecb-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h/chunk-a64642964ecb-00004-of-00005_research.md` |
| 5 | 1048576-1209088 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h/chunk-a64642964ecb-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a64642964ecb-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`

Partial-view note: this chunk is a large, generated-style bitfield definition header for AMD DCE 11.0 display hardware. It defines `*_MASK` and `*__SHIFT` macros, with a conventional `REGISTER__FIELD_MASK` / `REGISTER__FIELD__SHIFT` naming scheme under the `DCE_11_0_SH_MASK_H` include guard. There is no executable logic here; the file is a hardware contract layer that lets C code pack/unpack MMIO register fields correctly.

Important symbol groups visible in this chunk:
- Power-gating and interrupt control: `PIPE*_PG_*`, `DCFEV0_PG_*`, `DCPG_INTERRUPT_*`, `DC_PGFSM_*`, `DCI_MEM_PWR_*`, `DCI_SOFT_RESET`, `DCIO_SOFT_RESET`.
- Backlight / adaptive brightness: `BL1_PWM_*`, `DC_ABM1_*`, `ABM_TEST_DEBUG_*`, `LVTMA_PWRSEQ_*`, `BL_PWM_*`.
- Timing generator / scanout: extensive `CRTC_*` definitions covering totals, blanking, syncs, stereo, interrupts, CRC windows/data, test patterns, snapshotting, and master-update/double-buffer controls.
- Analog and clocking blocks: `DAC_*`, `REFCLK_CNTL`, `DPREFCLK_CNTL`, `DCCG_*`, `DENTIST_DISPCLK_CNTL`, `PIXCLK*_RESYNC_CNTL`, `PHYPLL_PIXCLK_CNTL`.
- Memory/display interfaces: `DMIF_*`, per-pipe arbitration and request limits, `DVMM_*`, `MCIF_*`, `RBBMIF_*`.
- External IO / PHY / GPIO: `UNIPHY*_*`, `AUX*_IMPCAL`, `DCIO_*`, `DC_GPIO_*`, `DC_PINSTRAPS`, `DC_PAD_EXTERN_SIG`.

Dependencies and integration role:
- Direct code dependency is only the C preprocessor.
- Semantically, these macros are meant to pair with matching register-address headers and MMIO read/write helpers elsewhere in the driver.
- This header is ABI-relevant in the hardware sense: every constant encodes fixed register field layout, so higher-level DRM/AMDGPU display code depends on it for correct programming of clocks, scanout, power, PHYs, and GPIO/DDC/HPD plumbing.

Risks:
- Any wrong mask/shift silently misprograms hardware; failures would appear as display timing bugs, HPD/DDC failures, power-state issues, or unstable link training.
- The file has no type safety or field-width validation; callers must manually apply masks/shifts correctly.
- Repetition across instances (`PIPE0..7`, `CRTC0..5`, `UNIPHYA..G`, DDC/HPD banks) makes copy/paste or generation defects hard to spot in review.
- As a partial chunk, it ends mid-definition (`DC_GPIO_PWRSEQ_Y...`), so analysis should not assume completeness of the file or later macro groups.

Study notes:
- Read this as a register taxonomy, not as normal source code. The fastest approach is to group macros by hardware block and map repeated instance patterns.
- The `*_MASK`/`*_SHIFT` pairs indicate field width and placement; single-bit enables typically have `MASK 0x1`-style shapes, while packed status/config fields expose the layout of the underlying register.
- The visible chunk suggests this header is mostly auto-generated from register documentation, so debugging should usually start from the consuming register-write sites rather than from this file itself.

### Chunk 2: `chunk-a64642964ecb-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h` (chunk)

**Purpose**  
This chunk is a pure bitfield-definition header for AMD DCE 11.0 display hardware registers. It exposes `*_MASK` and `*_SHIFT` macros so driver code can pack/unpack register fields without hardcoding bit positions. There is no executable logic here; the value is in the naming contract.

**Important visible symbol families**  
- `DC_GPIO_*`, `PHY_AUX_CNTL`, `DC_GPIO_I2CPAD_*`: GPIO, AUX/DDC/I2C pad control, pad strengths, sync/vsync/hsync inputs, power-sequencing signals.
- `DVO_*`, `DAC_MACRO_CNTL_RESERVED*`, `UNIPHY_MACRO_CNTL_RESERVED*`, `DCRX_PHY_MACRO_CNTL_RESERVED*`, `DPHY_MACRO_CNTL_RESERVED*`: analog / link-phy related control and large blocks of reserved full-register fields.
- `GRPH_*`: primary graphics plane programming:
  - format/tiling/layout in `GRPH_CONTROL`
  - primary/secondary/compression surface addresses and high-address registers
  - pitch, crop/start/end, flip/update control, interrupt status, DFQ/XDMA/underflow handling
  - stereo sync, rotation, surface counters
- Color pipeline blocks:
  - `INPUT_GAMMA_CONTROL`
  - `PRESCALE_*`
  - `INPUT_CSC_*`, `OUTPUT_CSC_*`, `COMM_MATRIXA/B_*`
  - `DENORM_CONTROL`, `OUT_ROUND_CONTROL`, `OUT_CLAMP_*`
  - `DEGAMMA_CONTROL`, `GAMUT_REMAP_*`, `REGAMMA_*`
  - `DC_LUT_*`
- `CUR_*`: hardware cursor enable, mode, address, hotspot, stereo, update/locking.
- `DVMM_*`: page-table / PTE behavior for display memory access.
- `DIG_*`, `TMDS_*`, `HDMI_*`, `AFMT_*`: digital frontend/backend, TMDS/HDMI packetization, CRC/test patterns, audio infoframes, IEC60958 channel status, ACR, generic packets.
- `DMCU_*`, `MASTER_COMM_*`, `SLAVE_COMM_*`, `DMCU_PERFMON_*`: display microcontroller control, RAM access, firmware windowing/checksum, interrupt routing, host/uC comms, and performance monitor interrupt status.

**Dependencies / integration role**  
- Intended to be consumed by companion register-address headers and register access helpers/macros in the AMD display stack.
- The naming scheme strongly implies a standard usage pattern like:
  - clear field bits with `~FOO__BAR_MASK`
  - insert value with `(value << FOO__BAR__SHIFT) & FOO__BAR_MASK`
  - extract value with `(reg & FOO__BAR_MASK) >> FOO__BAR__SHIFT`
- This file is ABI-adjacent: any mismatch between these masks/shifts and actual silicon programming would directly corrupt register writes.

**Risks visible in this chunk**  
- Chunk boundary truncation: the first visible token is incomplete (`Y__DC_GPIO_ENA_BL_Y__SHIFT 0x10`), so this is not a self-contained file view.
- ASIC-family specificity: these macros are clearly for `dce_11_0`; reusing them with a different DCE/DCN generation would be dangerous.
- Reserved-register fields (`*_RESERVED*`) occupy large parts of the chunk; writing them casually would be risky because semantics are intentionally unspecified here.
- Several interrupt/status blocks define both “occurred” and “clear/ack” bits at the same positions. Consumer code must understand write-one-to-clear vs read-only semantics from the real register spec; this header alone does not encode that behavior.
- Address registers are split into low/high parts for surfaces and cursor buffers, so callers must combine them correctly for full addresses.
- Many graphics fields encode tiling/pipe/bank/array modes; invalid combinations are not prevented by this header.

**Study notes**  
- Treat this file as a dictionary, not logic. The useful unit is the register family, not individual macros.
- The most operationally important clusters in this chunk are `GRPH_*`, `CUR_*`, `DC_LUT_*`/`REGAMMA_*`, `DIG_*`/`HDMI_*`/`AFMT_*`, and `DMCU_*`.
- For later code reading, map consumer code by these families:
  - plane programming and flips -> `GRPH_*`
  - cursor updates -> `CUR_*`
  - color management -> `CSC`, `LUT`, `DEGAMMA`, `REGAMMA`, `GAMUT_REMAP`
  - HDMI/audio packet generation -> `HDMI_*`, `AFMT_*`
  - microcontroller power/firmware/interrupt plumbing -> `DMCU_*`
- The file appears highly repetitive and likely generated from hardware register descriptions, so correctness depends more on source generation/spec alignment than on hand-maintained logic in this header.

### Chunk 3: `chunk-a64642964ecb-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCE 11.0 display hardware. It does not contain executable logic; it defines `*_MASK` and `__SHIFT` macros that let driver code pack/unpack fields in MMIO registers without hardcoding bit positions. The visible span is heavily Display Core / display-pipeline oriented.

Purpose and visible coverage:
- `DMCU_PERFMON_INTERRUPT_*` and `DMCU_DPRX_INTERRUPT_*` macros describe interrupt enables, status, clears, and IRQ routing into the display microcontroller for perfmon counters and DP receiver/AUX/link error events.
- `DP_*` macros cover DisplayPort link state, stream enable/status, MSA/colorimetry, training patterns, DPHY controls, AUX transport, secondary-data packets, MST/MSE scheduling, CRC/debug, and fast-training support.
- `DVO_*`, `FBC_*`, `FMT_*`, `LB*`, `MVP_*`, `SCL*`, `COL_MAN_*`, `GAMMA_*`, and `UNP_*` define fields for legacy DVO output, framebuffer compression, formatter/dither/CRC, line buffer, multi-view pipeline, scaler, color-management/gamma, and graphics unpack/surface state.
- The tail includes legacy `VGA_*`, `SEQ*`, `CRT*`, `ATTR*`, `GRA*`, plus `PLL_*`, `PPLL_*`, `DISPPLL_*`, and `UNIPHY_*` fields, showing this header spans both modern display blocks and VGA/clock/PHY compatibility programming.

Important symbols/configuration patterns:
- Naming is consistent: `REGISTER__FIELD_MASK` plus `REGISTER__FIELD__SHIFT`. Callers typically apply mask/shift pairs to compose register values or extract status bits.
- Many registers expose full interrupt triplets: occurred/status, clear/ack, and mask/enable. Examples visible in `DMCU_DPRX_INTERRUPT_STATUS1`, `AUX_INTERRUPT_CONTROL`, `LB_*_STATUS`, `PACK_FIFO_ERROR`, and `OUTPUT_FIFO_ERROR`.
- Double-buffer/update-lock semantics appear repeatedly in pipeline blocks, e.g. `SCL_UPDATE`, `SCLV_UPDATE`, `COL_MAN_UPDATE`, `UNP_GRPH_UPDATE`, `PLL_UPDATE_*`; these are critical for vblank-safe programming.
- Several duplicated block families (`LB`/`LBV`, `SCL`/`SCLV`, A/B CSC and gamma tables) indicate parallel luma/chroma or variant pipelines rather than unrelated functionality.

Dependencies and integration role:
- This header is ABI-like internal hardware metadata: other DRM/AMDGPU source files depend on these exact numeric definitions when programming ASIC registers.
- It is meant to be paired with register address/offset definitions and register read/write helpers elsewhere in the driver, but those are not visible in this chunk.
- Because the content is purely preprocessor constants, integration risk is in consumers: incorrect use of a mask/shift pair can silently program wrong hardware bits.

Risks:
- The file is large and repetitive, so copy/paste or generation errors are hard to spot manually; a wrong hex mask would compile cleanly but misconfigure hardware.
- Some fields use similarly named status/ack/mask bits with different semantics; mixing them up in callers is easy.
- Legacy VGA/PLL/UNIPHY and modern DP/scaler/color blocks coexist in one namespace-heavy header, increasing navigation difficulty and the chance of selecting the wrong macro family.
- Since this is a partial chunk, any review of completeness or cross-register consistency is inherently limited.

Study notes:
- Read this as a hardware schema, not algorithmic code. Group macros by prefix first: `DMCU_`, `DP_`, `AUX_`, `FMT_`, `SCL_`, `COL_MAN_`, `UNP_`, `VGA_`, `PLL_`, `UNIPHY_`.
- When tracing a feature in driver code, search for the register stem first, then verify every field uses the matching `MASK`/`SHIFT` pair from the same register family.
- The most integration-relevant concepts exposed here are interrupt plumbing, double-buffered update points, pixel format/color pipeline controls, surface address programming, and DP/AUX/PHY bring-up fields.

### Chunk 4: `chunk-a64642964ecb-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h` (chunk view)

This chunk is an auto-generated style register bitfield header for AMD DCE 11.0 display/audio hardware. It defines `*_MASK` and `*__SHIFT` macros for packing/unpacking MMIO register fields; there is no executable logic here, but it is part of the driver’s hardware programming ABI because register writes elsewhere depend on these exact constants.

**Purpose**
- Encodes per-register field layouts for multiple DCE IP blocks visible in this chunk: `UNIPHY*`, `DPG*`/`DPGV*`, `AZALIA*`, `BLND*`, `WB*`/`CNV*`, `DCFE*`/`DCFEV*`, `DC_HPD*`, `DISP_INTERRUPT_STATUS*`.
- Supports common driver bitfield operations such as clearing a field with `MASK`, shifting values by `__SHIFT`, and decoding register reads.

**Important symbols/configuration patterns**
- Naming convention is uniform: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- `UNIPHY_*` covers display PHY/PLL and test/calibration controls, including PLL enable/reset/refclk/divider fields and TMDS/DP analog calibration fields (`UNIPHY_PLL_CONTROL*`, `UNIPHY_TMDP_REG*`, `UNIPHY_REG_TEST_OUTPUT*`).
- `DPG_*` and `DPGV0/1_*` define display pipe arbitration, urgency, DPM, stutter, and NB P-state watermarks. These are power-management/performance-tuning knobs for display fetch pipelines.
- `AZALIA_*`, `GLOBAL_*`, `CORB_*`, `RIRB_*`, stream descriptor, codec converter/pin, sink-info, CRC, and DTO macros cover the HD-audio controller plus HDMI/DP audio codec widgets. The chunk includes both controller-level HDA registers and codec verb-style parameter/control layouts for `F0` and `F2` function blocks, plus input/output endpoint variants.
- `BLND_*` exposes blender/global alpha/stereo/update/underflow state.
- `WB_*` and `CNV_*` expose writeback/capture, crop window, CSC matrices, CRC/test/debug, and input source select.
- `DCFE_*`/`DCFEV_*` define front-end clock gating, soft reset, memory power states, debug, and DMIF/video path memory control.
- `DC_HPD_*` and `DISP_INTERRUPT_STATUS*` define hotplug and interrupt status/control bitfields for display links, AUX, CRTC events, underflow, HPD RX, and related interrupts.

**Dependencies and integration role**
- This header depends conceptually on matching register address headers for DCE 11.0; by itself it only names field masks/shifts, not register offsets.
- It is consumed by lower-level DRM/AMDGPU display code that performs `RREG/WREG`-style MMIO access and needs exact bitfield constants for ASIC-specific programming.
- The repeated families (`F0` vs `F2`, input vs output, `DPGV0` vs `DPGV1`) show that higher-level code likely selects different register blocks or hardware instances while reusing the same bitfield-pack/unpack pattern.

**Risks**
- The file is mechanically repetitive and highly sensitive to copy/paste or generation errors; a single wrong mask/shift silently corrupts hardware programming.
- Many fields have nearly identical names across blocks and functions (`AUDIO_DESCRIPTOR*`, `MULTICHANNEL*`, `PIN_CONTROL*`), so cross-block confusion is a real maintenance risk.
- This chunk is only a partial view: it begins mid-definition and ends truncated in `DISP_INTERR...`, so local completeness cannot be assumed from the prompt.
- Macros assume fixed register widths and exact ASIC layout; reuse outside DCE 11.0 or against mismatched register-offset headers would be unsafe.

**Study notes**
- Read this file by block, not linearly: `UNIPHY` -> `DPG` -> `AZALIA/HDA` -> `BLND/WB/CNV` -> `DCFE/DCFEV` -> `HPD/interrupts`.
- Treat it as a hardware schema. The value is in identifying which subsystem owns a field, not in the macro bodies themselves.
- For code tracing, search for a register stem without the field suffix, then see how callers compose values with these `MASK`/`SHIFT` pairs.
- The dense `AZALIA` region is effectively a map of controller registers plus HDMI/DP codec widget verbs and capabilities; separating controller, converter, pin, and input-path groups makes it more tractable.

### Chunk 5: `chunk-a64642964ecb-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h` (partial chunk)

This chunk is a pure register-field definition header for AMD DCE 11 display hardware. It contains `#define` pairs of the form `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, so driver code can extract/set packed MMIO bitfields without hardcoding literals. There are no functions, types, or control flow here; the file’s value is ABI-level correctness for hardware programming.

Important visible groups:
- `DISP_INTERRUPT_STATUS_CONTINUE3` through `...10`: chained display interrupt status words. These cover per-pipe/per-link interrupts such as `CRTCx_VERTICAL_INTERRUPTn`, vblank/vline, hotplug (`DC_HPDx`), AUX completion, DP fast-training completion, perf counters, and continuation bits like `...CONTINUE4_MASK`/`...CONTINUE5_MASK`.
- `DCO_*`: display clock/power/reset controls, including memory power state/control (`DCO_MEM_PWR_STATUS*`, `DCO_MEM_PWR_CTRL*`), clock gating (`DCO_CLK_CNTL*`), debug (`DPDBG_*`), and soft resets for formatter/DIG blocks (`DCO_SOFT_RESET`, `DIG_SOFT_RESET`, `DIG_SOFT_RESET_2`).
- `DC_I2C_*` and `GENERIC_I2C_*`: a large register surface for DDC and generic I2C engines. Visible fields cover arbitration, interrupt ack/mask bits, SW/HW status, per-DDC speed/setup registers, transaction descriptors, EDID detect controls, and read-request interrupts.
- `BLNDV_*`: blender control/update/underflow/debug registers for composition and stereo/blending behavior.
- `CRTCV_*`: a substantial timing-generator block for one CRTC instance, including totals/blank/sync windows, trigger sources, force-count/vsync controls, stereo and snapshot support, interrupt control, CRC windows/data, static-screen detection, 3D structure control, test pattern generation, and vertical interrupt programming.
- `XDMA_*`: XDMA master/slave/MMIO control fields for memory/PCIe transfer setup, urgency, clock/power gating, tiling, performance measurement, NACK/error status, cache/channel geometry, and remote/local surface addressing.

Dependencies and integration role:
- This header is self-contained preprocessor data, but it is only useful when paired with register address definitions and register read/modify/write code elsewhere.
- The naming convention implies generated hardware-spec bindings: software can compute `field = (reg & MASK) >> SHIFT` and compose writes with shifted values.
- Because these are hardware-facing constants, they sit on the ABI boundary between the kernel driver and the DCE 11 register map; mistakes here propagate directly into incorrect programming of interrupts, clocks, I2C/DDC, scan timing, or DMA.

Risks visible from this chunk:
- Bitfield correctness is all-or-nothing. A wrong mask/shift silently targets the wrong field or adjacent fields.
- Many registers are repetitive across instances (`DDC1..6`, `DIGA..G`, `CRTC vertical interrupt 0/1/2`), which makes copy/paste or generation mistakes hard to spot in review.
- Several fields are control/ack/mask/status bits with near-identical names; misuse in call sites could clear interrupts unintentionally or leave them masked.
- The chunk begins mid-token (`UPT_STATUS_CONTINUE3...`), so this view is incomplete at the front boundary; any analysis of nearby macro continuity should account for truncation.

Study notes:
- Read this file as a hardware map, not logic. Group by prefix (`DC_I2C_`, `CRTCV_`, `XDMA_`) to understand subsystem boundaries.
- The most reusable pattern is `MASK` + `SHIFT`; any consuming code should use that consistently rather than magic numbers.
- For later code reading, this chunk is most relevant when you encounter interrupt handling, EDID/DDC transactions, CRTC timing setup, blender/stereo configuration, or XDMA surface transfer programming in the AMD DRM driver.
