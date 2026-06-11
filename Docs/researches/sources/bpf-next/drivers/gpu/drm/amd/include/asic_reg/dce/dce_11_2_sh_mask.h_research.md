# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h/chunk-95d2f0b2f38c-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h/chunk-95d2f0b2f38c-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h/chunk-95d2f0b2f38c-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h/chunk-95d2f0b2f38c-00004-of-00005_research.md` |
| 5 | 1048576-1285290 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h/chunk-95d2f0b2f38c-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-95d2f0b2f38c-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h` (chunk 1/5)

- **Purpose:** Hardware register field-definition header for AMD DCE 11.2 display blocks. It provides compile-time `#define` constants for bit masks and bit shifts, not executable logic. This is the bitfield companion to register-address headers used by low-level DRM/AMDGPU MMIO programming.
- **Important symbols/configuration:** The file follows a strict generated naming scheme:
  - `REGISTER__FIELD_MASK` gives the raw bitmask.
  - `REGISTER__FIELD__SHIFT` gives the field’s bit position.
  - Example families visible here: `PIPE*_PG_*` for pipe power gating, `DCPG_INTERRUPT_*` and `DC_PGFSM_*` for display power-gating control/state, `BL1_PWM_*` and `DC_ABM1_*` for backlight/ABM, `CRTC_*` for timing/interrupt/test-pattern/stereo control, `DAC_*` for analog output, `PERFCOUNTER_*`/`PERFMON_*` for counters, `DCCG_*`/`REFCLK_*`/`DPREFCLK_*` for clocks, `DMIF_*`/`DVMM_*`/`MCIF_*`/`DCI_*` for memory interface and VM/power state, `UNIPHY*` and `UNIPHYLP*` for digital PHY/link/xbar/impcal, `LVTMA_*` for panel power sequencing, and `DC_GPIO_*`/`DC_GPIO_DDC*` for GPIO/DDC pads.
- **Dependencies:** This header is only useful together with matching register offset definitions and register-access helpers elsewhere in the AMD display driver stack. The macros are intended to be consumed by code that packs/unpacks MMIO register values; they do not stand alone.
- **Integration role:** These constants are effectively part of the driver-to-hardware interface contract. Any code that enables clocks, configures timing generators, services interrupts, manages pipe power, sets backlight behavior, programs PHY routing, or inspects status bits depends on these exact encodings matching the ASIC spec.
- **Risks:** 
  - The file is almost certainly generated from hardware documentation; manual edits are high risk.
  - Reserved and debug fields (`*_RESERVED*`, `*_DEBUG*`, `*_TEST_DEBUG*`) should be treated cautiously because misuse can destabilize hardware bring-up or diagnostics.
  - Similar repeated blocks (`PIPE0`..`PIPE7`, `CRTC0`..`CRTC5`, `UNIPHYA`..`UNIPHYG`) invite copy/paste mistakes in consuming code.
  - This chunk is only a partial view and ends mid-definition (`DC_GPIO_DDC2_MASK`), so category coverage is incomplete.
- **Study notes:** Read this file as a hardware taxonomy, not business logic. The fastest way to use it is by grouping registers by subsystem:
  - Power/clock gating: `PIPE*_PG_*`, `DCPG_*`, `DCCG_*`, `DCI_MEM_PWR_*`
  - Scanout/timing: `CRTC_*`
  - Backlight/image adaptation: `BL1_PWM_*`, `DC_ABM1_*`
  - Memory/VM: `DMIF_*`, `DVMM_*`, `MCIF_*`
  - Output PHY/routing: `UNIPHY*`, `DCIO_*`, `LVTMA_*`
  - GPIO/AUX/DDC: `DC_GPIO_*`
  
  For reverse-reading driver code, search for register names first, then use the paired `_MASK`/`_SHIFT` definitions to decode which field is being programmed.

### Chunk 2: `chunk-95d2f0b2f38c-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`

This chunk is a pure preprocessor register-field map for AMD DCE 11.2 display hardware. It defines `*_MASK` and `*__SHIFT` constants for MMIO register bitfields, with no functions, structs, or executable logic. The visible span covers several hardware domains: GPIO/DDC/AUX/HPD/pad control, graphics plane (`GRPH_*`), cursor/LUT/color pipeline, digital encoder/TMDS/HDMI/AFMT audio, and DMCU microcontroller control.

Important symbol groups:
- GPIO and display I/O: `DC_GPIO_DDC[2-6]_MASK/A/EN/Y`, `DC_GPIO_DDCVGA_*`, `DC_GPIO_SYNCA_*`, `DC_GPIO_GENLK_*`, `DC_GPIO_HPD_*`, `DC_GPIO_PWRSEQ_*`, `DC_GPIO_AUX_CTRL_[0-2]`, `DC_GPIO_HPD_CTRL_[0-1]`, `PHY_AUX_CNTL`, `DC_GPIO_I2CPAD_*`. These describe pin muxing, pull/power settings, pad strengths, receive enables, AUX/HPD analog tuning, and hotplug/DDC wiring.
- Display pipe / graphics plane: `GRPH_CONTROL`, `GRPH_*SURFACE_ADDRESS*`, `GRPH_PITCH`, `GRPH_UPDATE`, `GRPH_FLIP_CONTROL`, `GRPH_DFQ_*`, `GRPH_INTERRUPT_*`, `GRPH_STEREOSYNC_FLIP`, `HW_ROTATION`, `GRPH_XDMA_*`, `GRPH_SURFACE_COUNTER_*`. These define framebuffer layout, tiling, flips, interrupts, compression, recovery, and DMA/underflow instrumentation.
- Color pipeline and cursor: `INPUT_CSC_*`, `OUTPUT_CSC_*`, `COMM_MATRIX*`, `DENORM_CONTROL`, `OUT_CLAMP_CONTROL_*`, `DEGAMMA_CONTROL`, `GAMUT_REMAP_*`, `REGAMMA_*`, `DC_LUT_*`, `DCP_SPATIAL_DITHER_CNTL`, `CUR_*`. These constants map the programmable color transforms, LUT packing, dithering, and hardware cursor state.
- Digital output / HDMI / audio: `DIG_FE_CNTL`, `DIG_BE_CNTL`, `DIG_*PATTERN*`, `DIG_FIFO_STATUS`, `TMDS_*`, `HDMI_*`, `AFMT_*`. These cover encoder frontend/backend routing, TMDS test/control patterns, HDMI packet generators, ACR/N/CTS values, InfoFrames, IEC60958 channel status, and AFMT audio packetization.
- Microcontroller and reserved areas: `DMCU_*` plus large runs of `*_RESERVED*` macros for DAC/UNIPHY/DCRX/DPHY macro control spaces. The reserved ranges still matter as fixed register layouts even though they have no named subfields.

Dependencies and integration role:
- This header depends only on the C preprocessor; its real dependency is on code that reads/writes hardware registers and combines these masks/shifts with register address definitions from companion ASIC headers.
- It is ABI/binary-tooling relevant because these constants encode exact hardware register layouts. Driver code, firmware-facing code, crash dumps, tracing, and register programming helpers rely on these values being exact.
- The `MASK`/`SHIFT` pairing strongly suggests use with standard read-modify-write idioms: extract with mask+shift, compose fields by shifting into masked positions.

Risks:
- This is almost certainly generated data; manual edits are high risk because a single wrong hex mask or shift silently misprograms hardware.
- The chunk is partial and starts mid-token (`IO_DDC2_MASK__...` lacks a visible `#define`), so this excerpt alone is not safe for standalone compilation analysis.
- Repetition increases copy/paste risk, especially in families like `DDC[2-6]`, `HPD[1-6]`, `REGAMMA_CNTL[A/B]_REGION_*`, and the many `*_RESERVED*` blocks.
- Reserved-register definitions should not be repurposed casually; they document address space occupancy, not supported semantics.

Study notes:
- Read this file as a schema, not logic: each register field is named `<REGISTER>__<FIELD>_MASK` plus `<REGISTER>__<FIELD>__SHIFT`.
- Group by subsystem when studying; the visible ordering moves from physical pads/GPIO into scanout/color blocks, then digital encoder/HDMI/audio, then DMCU.
- For reverse-tracing driver behavior, `GRPH_*`, `CUR_*`, `INPUT/OUTPUT_CSC_*`, `REGAMMA_*`, `HDMI_*`, `AFMT_*`, and `DMCU_*` are the highest-signal families in this chunk.

### Chunk 3: `chunk-95d2f0b2f38c-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h` (chunk)

This chunk is a generated-style register bitfield header for AMD DCE 11.2 display hardware. It defines `#define` constants for bit `MASK` and `SHIFT` pairs, with no executable logic. The visible portion centers on display microcontroller interrupts, DisplayPort/AUX blocks, framebuffer compression, formatters, line buffers, multi-view/mixer plumbing, scalers, and color-management coefficients.

Important symbol groups visible here:
- `DMCU_INTERRUPT_STATUS*`, `DMCU_INTERRUPT_TO_*`, `DMCU_PERFMON_INTERRUPT_*`, `DMCU_DPRX_INTERRUPT_*`: interrupt status, clear, enable, and XIRQ routing for the display microcontroller, including DCFE/DCFEV power/vblank events, perf counters, and DP receiver events.
- `MASTER_COMM_*`, `SLAVE_COMM_*`, `DC_DMCU_SCRATCH`, `DMCU_TEST_DEBUG_*`: mailbox/scratch/debug plumbing between host and DMCU.
- `DP_*`: DP link/video/secondary-data/PHY/AUX-facing control fields, including training, M/N timing, MSE slot allocation, CRC/debug, and secondary packet enables.
- `AUX_*`: AUX engine control/status/data/DPHY tuning/GTC sync error reporting.
- `DVO_*`, `FBC_*`, `FMT_*`, `LB_*`, `LBV_*`, `MVP_*`, `SCL_*`, `SCLV_*`, `COL_MAN_*`, `INPUT_CSC_*`, `PRESCALE_*`: masks for downstream output formatting, compression, line-buffering, stereo/multipipe mixing, scaling, and color conversion.

Dependencies and integration role:
- This header is usable only with matching register address headers and MMIO read/modify/write helpers elsewhere in the AMD DRM driver.
- The naming convention implies consumers build register values as `(value << ...__SHIFT) & ...__MASK` and decode status fields similarly.
- The file is ABI/tooling-relevant because these constants define the hardware programming contract for DCE 11.2 register layouts.

Risks and caveats from this chunk:
- It is mechanically repetitive; correctness depends on exact macro names and paired `MASK`/`SHIFT` usage. A wrong macro silently programs the wrong bits.
- Many interrupt fields use the same bit for `..._OCCURRED` and `..._CLEAR`; callers must understand write-1-to-clear semantics rather than treating them as separate fields.
- The chunk is partial and cut mid-stream: it starts on a truncated macro (`NT_CLEAR_MASK 0x1000`) and ends in the middle of `PRESCALE_VALUES_G__...`, so it should not be treated as a complete view of the header.
- Because there are no enums/types/functions, discoverability is low; study is easier if grouped by hardware block rather than reading linearly.

Study notes:
- Read this as a hardware map, not hand-written logic.
- The most useful pattern is the repeated trio/quartet: status/clear, enable mask, IRQ select, then debug.
- For driver flow tracing, start from a runtime register name in code and come back here only to resolve the exact bitfield constants.

### Chunk 4: `chunk-95d2f0b2f38c-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`

This chunk is a generated-style register bitfield header for DCE 11.2 display hardware. It contains only preprocessor constants, mainly `*_MASK` and `*_SHIFT` macros, used to pack/unpack MMIO register fields without hardcoding bit positions in driver logic. The visible slice covers several hardware blocks: color management (`PRESCALE_*`, `OUTPUT_CSC_*`, `DENORM_*`, `GAMMA_CORR_*`, `INPUT_GAMMA_*`, `COL_MAN_*`), graphics/unpacker state (`UNP_GRPH_*`, `UNP_DVMM_*`, `UNP_CRC_*`, `UNP_HW_ROTATION_*`), legacy VGA/CRTC/attribute/graphics sequencer registers, display pipe governor/watermark control (`DPG*`/`DPGV*`), and Azalia/HD-audio controller plus codec endpoint registers (`AZALIA_*`, `CORB_*`, `RIRB_*`, stream descriptor fields, codec pin/converter capabilities).

Important symbols follow a strict naming scheme: register name, then field name, then either `_MASK` or `__SHIFT`, for example `OUTPUT_CSC_C11_C12_A__OUTPUT_CSC_C11_A_MASK` and `UNP_GRPH_CONTROL__GRPH_ARRAY_MODE__SHIFT`. That convention is the main “API” of the file. The chunk also shows replicated register families for multiple instances or hardware variants, such as `A`/`B` CSC and gamma banks, `DPG` vs `DPGV0`/`DPGV1`, `AZALIA_F0` vs `AZALIA_F2`, and input/output codec paths. Dependencies are implicit rather than textual: call sites need matching register-offset headers and helper code that reads/writes 32-bit registers. Integration-wise, these macros are ABI-critical for the AMD DRM driver’s hardware programming path: plane setup, flips, LUT programming, FIFO/debug handling, VGA compatibility, watermark tuning, and HDMI/DP audio codec/control flows all rely on these exact bit encodings.

Risks in this chunk are mostly maintenance and correctness hazards. The file is enormous and highly repetitive, so hand edits are error-prone; near-duplicate symbols across families make copy/paste mistakes easy; incorrect mask/shift pairing would silently misprogram hardware. The chunk also begins mid-definition (`PRESCALE_SCALE_G__SHIFT 0x10`), which is a reminder that chunk-local reading can miss paired definitions or surrounding comments. Study notes: treat the file as a machine-generated hardware map, not business logic; read it by subsystem prefix; verify each field against its corresponding register family before use; and when tracing behavior, pair this header with the code that composes register values rather than trying to reason from the macros alone.

### Chunk 5: `chunk-95d2f0b2f38c-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`

This chunk is the tail of a register-field macro header for AMD DCE 11.2 display hardware. It contains only preprocessor constants, mainly paired `*_MASK` and `*__SHIFT` definitions that describe bit layouts inside MMIO registers. The visible close `#endif /* DCE_11_2_SH_MASK_H */` and the repetitive naming strongly suggest generated hardware-interface data rather than handwritten logic.

Important symbol groups visible here:
- `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_*`: HDMI/DP audio codec input/status/infoframe/channel-status fields.
- `BLND_*` and `BLNDV_*`: blender control, stereo mode, update locking, underflow, and debug fields for two related blending blocks.
- `WB_*`, `CNV_*`: writeback/conversion path controls, CSC coefficients/clamps, CRC/test/debug, warm-up, crop/window/source sizing.
- `DCFE_*`, `DCFEV_*`: display front-end clock/reset/memory-power/flush/debug definitions, including video variants and DMIFV memory power state.
- `DC_HPD_*`, `DISP_INTERRUPT_STATUS*`: hotplug detect and a very large interrupt-status bitmap chain spanning many display pipes, AUX channels, perf counters, and writeback blocks.
- `DC_I2C_*` and `GENERIC_I2C_*`: DDC/I2C transaction programming, arbitration, interrupt/status, per-DDC timing/setup, EDID detect, and GPIO-style generic I2C pin control.
- `CRTCV_*`: timing-generator fields for a video CRTC path, including totals, blank/sync, CRC windows, colors, and start-line behavior.
- `XDMA_*`: cross-GPU/display DMA client, tiling, urgent/NACK/perf/clock/power/cache/pipe/channel registers.
- `CMD_BUS_*`, `COMMON_*`, `FREQ_CTRL*`, `PPLL_*`, `DPCSTX_*`: PHY/PLL/DisplayPort transmitter low-level analog/digital tuning and update controls.

Dependencies and integration role:
- This header depends only on the C preprocessor; there are no structs, enums, or functions in the visible chunk.
- Its constants are meant to be consumed by register programming code that packs/unpacks fields with shifts and masks when reading/writing ASIC registers.
- The naming convention is the ABI here: external code must match the exact register and field names generated into this header.

Risks visible from this chunk:
- No type safety or helper abstraction: callers can easily apply the wrong mask/shift pair or write unvalidated field values.
- The file is enormous and mechanically repetitive, so silent generation errors would be hard to spot in review.
- Near-duplicate blocks (`BLND` vs `BLNDV`, `DCFE` vs `DCFEV`, many per-lane/per-channel copies) raise maintenance risk if later code assumes equivalence where hardware differs.
- Interrupt/status definitions are spread across chained `DISP_INTERRUPT_STATUS_CONTINUE*` registers; off-by-one register selection or incorrect continuation handling would be easy.
- The chunk starts mid-token (`ANNEL7_ENABLE...`), so this partial view should not be used to validate the very first visible define.

Study notes:
- Read this as a hardware schema, not logic. The useful unit is the register family, not individual macros.
- For navigation, group by prefix first: audio (`AZALIA`), blender (`BLND*`), writeback/convert (`WB`/`CNV`), front-end (`DCFE*`), interrupts/HPD, I2C/DDC, timing (`CRTCV`), DMA (`XDMA`), PHY/PLL (`PPLL`, `DPCSTX`, `COMMON`).
- The consistent `FIELD_MASK` plus `FIELD__SHIFT` pairing implies standard usage: mask, shift, and combine values into register words; reverse for extraction.
