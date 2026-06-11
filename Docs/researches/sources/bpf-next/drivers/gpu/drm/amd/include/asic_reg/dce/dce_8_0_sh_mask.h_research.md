# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h/chunk-945e52c52b59-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h/chunk-945e52c52b59-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h/chunk-945e52c52b59-00003-of-00004_research.md` |
| 4 | 786432-874152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h/chunk-945e52c52b59-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-945e52c52b59-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h` (chunk `00001-of-00004`)

- **Purpose:** This header is a DCE 8.0 display-engine register field map for AMD DRM. It defines bit masks and shift constants for MMIO register fields, not executable logic. It is ABI/tooling-relevant because driver code uses these constants to program hardware register layouts exactly.

- **Important symbols/configuration:** The file consistently exposes pairs like `FOO__BAR_MASK` and `FOO__BAR__SHIFT`, enabling read/modify/write field packing. Visible register families include:
  - `PIPE[0-5]_PG_*`: per-pipe power-gating control/status.
  - `BL1_*`, `DC_ABM1_*`: backlight PWM and adaptive backlight management.
  - `CRTC_*`: display timing, blanking, sync, stereo, interrupts, CRC/test-pattern, update-lock, trigger, snapshot, GSL/external sync.
  - `DAC_*`: analog output enable/source/CRC/autodetect/power/FIFO/comparator.
  - `PERFCOUNTER_*`, `PERFMON_*`: display performance counters and debug capture.
  - `DCCG_*`, `PLL_*`, `DENTIST_*`, `PIXCLK*`, `DP_DTO*`: clock-generation, DTO, PLL, ramping, and frequency-change controls.
  - `DCFE*`, `DMIF_*`, `MCIF_*`: front-end soft reset, memory interface, arbitration, buffering, and watermark controls.
  - `DIG_*`, `UNIPHY_*`, `AUX*`, `DCIO_*`: digital link reset, PHY impedance calibration, AUX pad tuning, and IO debug.
  - `DC_GPIO_*`, `HPD`, `DDC*`, `GENLK`, `PWRSEQ`, `LVTMA_*`: GPIO pad muxing, DDC/AUX/HPD pins, genlock/swaplock, and panel power sequencing.

- **Dependencies:** This header is standalone except for its include guard. In practice it depends on companion register-address headers and driver helper macros/functions that apply masks/shifts to MMIO accesses. The naming strongly implies generated data from ASIC register specifications.

- **Integration role:** This is a low-level contract layer between AMD display driver code and DCE 8.0 hardware. Higher-level DRM/display routines will use these constants to:
  - enable/disable blocks and clocks,
  - configure timing generators and interrupts,
  - drive panel/backlight state,
  - manage memory request paths and performance counters,
  - inspect debug/status fields without hardcoding literals.

- **Risks:** 
  - Any wrong mask/shift here causes silent hardware misprogramming across many call sites.
  - Macros are globally visible and numerous; collision/readability risk is high.
  - Repetition across pipes/links increases copy/paste or generation drift risk.
  - Because this is raw register description data, there is no type safety, range checking, or semantic grouping beyond naming.
  - This chunk ends mid-definition (`DVO_VREF_CONTROL__DVO_VREFCAL_MASK`), so analysis is necessarily partial.

- **Study notes:** 
  - Treat the file as data, not logic; understanding comes from grouping by register prefix.
  - The register naming pattern is stable: `REGISTER__FIELD_MASK` plus `REGISTER__FIELD__SHIFT`.
  - Repeated numbered blocks (`PIPE0..5`, `CRTC0..5`, `DDC1..6`) show hardware instances are modeled as separate registers, not arrays in C.
  - For code reading, start from subsystems most likely used by runtime paths: `CRTC_*`, `DMIF_*`, `DCCG_*`, `PLL_*`, and GPIO/DDC/HPD blocks.
  - This header is likely best read together with the matching address-definition header and the register write helpers that compose field values.

### Chunk 2: `chunk-945e52c52b59-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h`

Partial-view notes for a generated register-field header for AMD DCE 8.0 display hardware. This chunk is entirely preprocessor definitions of bit masks and shift positions, using the consistent pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. It is not executable logic; its purpose is to let low-level DRM/display code pack and unpack MMIO register fields without hardcoding bit positions.

Purpose and important symbols: the visible chunk covers several hardware domains. `UNIPHY*`, `UNIPHY_PLL_*`, `UNIPHY_TX_CONTROL*`, `UNIPHY_LINK_CNTL`, and `UNIPHY_CHANNEL_XBAR_CNTL` describe PHY/serializer, PLL, lane, and link-training controls. `GRPH_*`, `OVL_*`, `CUR_*`, `CUR2_*`, `GRPH_UPDATE`, `OVL_UPDATE`, `*_SURFACE_ADDRESS*`, `*_PITCH`, and `*_STEREOSYNC_FLIP` define primary/overlay/cursor plane programming, flipping, stereo sync, and surface queue state. `INPUT_CSC_*`, `OUTPUT_CSC_*`, `COMM_MATRIX*`, `DEGAMMA_*`, `REGAMMA_*`, `GAMUT_REMAP_*`, `DC_LUT_*`, `DCP_SPATIAL_DITHER_*`, and `DCP_CRC_*` cover the color pipeline, LUT programming, gamut/gamma transforms, dithering, and CRC/debug sampling. `DIG_*`, `HDMI_*`, `TMDS_*`, `LVDS_*`, `AFMT_*`, and `DIG_BE/FE_*` cover digital encoder front/back-end routing, HDMI/TMDS packetization, LVDS formatting, and audio infoframe / IEC-60958 state. Connector-management blocks appear in `DC_HPD[1-6]_*`, `DC_I2C_*`, `GENERIC_I2C_*`, `DP_AUX[1-6]_DEBUG_*`, and large `DISP_INTERRUPT_STATUS*` bitmaps. The chunk also includes `DMCU_*` plus `MASTER_COMM_*` / `SLAVE_COMM_*`, exposing the embedded display microcontroller’s reset, firmware RAM access, interrupt routing, and host/uC mailbox registers.

Dependencies and integration role: this header depends conceptually on matching register-address headers and on driver helper macros/functions that apply these masks/shifts to MMIO reads/writes; those consumers are not shown here. Its integration role is hardware-contract glue: other AMD display-engine code uses these constants to compose register values, decode interrupt state, manage planes/connectors, and synchronize with the DMCU. Because these names encode hardware instances directly (`HPD1`..`HPD6`, `DDC1`..`DDC6`, `AUX1`..`AUX6`, `DIGA`..`DIGG`), the header also acts as a map of DCE 8.0 block topology.

Risks and study notes: the main risk is semantic misuse rather than algorithmic bugs. Many fields repeat with only instance-number changes, so using the wrong block’s mask is easy. Several macros expose reserved or raw-debug fields (`*_RESERVED*`, `*_DEBUG*`, `DOUT_SCRATCH*`, `DP_AUX*_DEBUG_*`), which are typically fragile and should not be treated as stable behavior without hardware documentation. Surface-address and update registers (`GRPH_*`, `OVL_*`, cursor blocks) are synchronization-sensitive: separate `PENDING`, `TAKEN`, `LOCK`, and stereosync bits imply ordering requirements in callers. The huge interrupt bitmap families (`DISP_INTERRUPT_STATUS` through `_CONTINUE9`) are especially important for tracing event routing, but also easy to misread because one logical interrupt domain is spread across chained registers. For study, treat the file as a taxonomy of DCE subsystems and follow one block at a time: plane programming, output encoder/audio, hotplug/I2C/AUX, then DMCU/interrupt plumbing.

### Chunk 3: `chunk-945e52c52b59-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h`

This chunk is a register bitfield mask/shift header for AMD DCE 8.0 display/audio hardware. It does not implement logic; it supplies compile-time constants that driver code uses to pack, extract, enable, acknowledge, and poll MMIO register fields. The naming pattern is consistent: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, with some paired status/clear/enable aliases sharing the same bit position.

Important visible symbol groups:
- `SLAVE_COMM_*`, `DMCU_TEST_DEBUG_*`, `DMCU_PERFMON_INTERRUPT_*`: mailbox/debug/performance-monitor control for the display microcontroller, with dense interrupt status, clear, route-to-UC, route-to-host, and XIRQ-selection fields split across multiple register banks.
- `DP_*` and `AUX_*`: DisplayPort link, pixel format, MSA, stream control, DPHY training/CRC/PRBS, secondary packet framing/audio, MSE slot allocation, AUX transactions, AUX arbitration, and AUX GTC sync control/status. These are central for link training, sideband/AUX messaging, debug, and timing synchronization.
- `DVO_*`, `FBC_*`, `FMT_*`, `LB_*`, `MVP_*`, `SCL_*`: output formatter, framebuffer compression, line-buffer, mixer/video path, and scaler programming. The macros expose tuning knobs for dithering, clamping, CRC, FIFO status, urgency, taps/ratios, viewport, overscan, and debug/test interfaces.
- Legacy display/audio blocks are also present: `GEN*`, `SEQ*`, `CRT*`, `GRA*`, `ATTR*`, `VGA_*`, `DxVGA_CONTROL`, plus `AZALIA_*`, `GLOBAL_*`, `CORB_*`, `RIRB_*`, and output stream descriptor fields for HD-audio/HDMI/DP audio codec and controller programming.

Dependencies and integration role:
- This header depends on external code to provide register addresses, MMIO read/write helpers, and field-composition idioms; by itself it is purely declarative.
- It is an ABI-adjacent hardware contract: any display, AUX, VGA, scaler, compression, or Azalia code touching DCE 8.0 registers will rely on these exact bit definitions.
- The wide coverage suggests the header is shared across multiple driver subsystems rather than being block-local.

Risks:
- It is easy to misuse because all fields are raw macros with no type safety or bounds checking; callers must mask/shift correctly and preserve unrelated bits in RMW sequences.
- Many status/clear/enable symbols intentionally reuse the same mask value; confusing semantic aliases can cause incorrect writes if the caller does not understand write-1-to-clear vs read-only status behavior.
- The file is large and repetitive, so copy/paste or generation errors are hard to spot manually.
- This chunk is partial and ends mid-definition (`...__SHIFT 0x`), so any local reasoning near the boundary is incomplete.

Study notes:
- Treat this as generated hardware-description data, not hand-written policy.
- Read it by subsystem rather than linearly: DMCU, DP/AUX, formatter/scaler/line-buffer, legacy VGA, then Azalia/HDA.
- The fastest way to understand calling code is to look for places that combine these macros into `value = (x << SHIFT) & MASK` or poll status/ack pairs using the same base register family.

### Chunk 4: `chunk-945e52c52b59-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h`

This chunk is the tail of a generated register-field header for AMD DCE 8.0 display hardware. It defines preprocessor constants of the form `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, used to encode/decode MMIO register bitfields without hardcoding literals in driver logic. There is no executable logic here; the file is part of the hardware register ABI surface.

Important visible register families:
- `AZALIA_*`: HDMI/DP audio codec and controller fields. The chunk covers HDA codec pin/converter controls for both `F0` and `F2` namespaces, including multichannel enable maps, lipsync, HBR, sink/manufacturer/product info, IEC 60958 channel-status overrides, audio descriptors, unsolicited response control, hot-plug/audio-enabled state, DTO/SCLK/DMA controls, CRC/debug, and latency/FIFO counters.
- `BLND_*`: display blender controls such as blend mode, alpha mode, global alpha, update locking, underflow interrupt state, and debug selectors.
- `SI_*`, `CNV_*`, `SISCL_*`: scan-input / conversion / scaling pipeline fields. These cover source/window sizing, CSC matrices and clamps, stereo/content selection, filter coefficient RAM programming, tap counts, scaling ratios, overflow/conflict interrupts, CRC test hooks, and backpressure counters.
- `XDMA_*`: display DMA / PCIe client configuration, tiling parameters, interrupt causes, clock/power gating, BIF status, performance/debug, and PG/AON debug registers.

Dependencies and integration role:
- These macros are meant to be consumed by companion register-address headers and low-level register access helpers elsewhere in the DRM AMD stack, where code typically does `value = (x << SHIFT) & MASK` or extracts `field = (reg & MASK) >> SHIFT`.
- The `F0`/`F2` codec namespaces suggest multiple function blocks or register banks with similar layouts but distinct addresses; callers must use the matching namespace consistently.
- This header is ABI-sensitive: every mask/shift pair must exactly match the ASIC programming model, because higher-level audio/display setup code depends on these encodings to program real hardware.

Risks visible from this chunk:
- It is entirely macro-driven, so there is no type safety, range checking, or compile-time enforcement that callers only write valid field values.
- Many registers have nearly identical `F0`/`F2` or repeated multichannel/descriptor patterns; copy/paste or generation drift would be hard to notice in review.
- Semantics are undocumented in-file beyond names, so understanding legal values still requires the ASIC spec or the call sites.
- Some fields are wide and performance-/power-critical (`XDMA_*`, clock gating, memory power state, DTO, scaler coefficient RAM); incorrect packing can cause silent hardware misbehavior rather than obvious software failures.

Study notes:
- Treat this as a decoding dictionary, not business logic.
- Read call sites by subsystem: HDMI/DP audio (`AZALIA_*`), compositor/blender (`BLND_*`), scaler/color-conversion (`CNV_*`/`SISCL_*`), and DMA/transport (`XDMA_*`).
- When tracing a register write, pair the `*_MASK` and `*_SHIFT` macros and note whether the register is control, status, debug, or test/CRC instrumentation.
