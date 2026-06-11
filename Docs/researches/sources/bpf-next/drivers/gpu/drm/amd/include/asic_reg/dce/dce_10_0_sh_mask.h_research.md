# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h/chunk-870944bf16da-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h/chunk-870944bf16da-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h/chunk-870944bf16da-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h/chunk-870944bf16da-00004-of-00005_research.md` |
| 5 | 1048576-1151371 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h/chunk-870944bf16da-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-870944bf16da-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h` (chunk 1/5)

**Purpose:** Partial view of a generated/maintained AMD DCE 10.0 register bitfield header. It supplies preprocessor constants for MMIO register field extraction/insertion, using the standard pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. This is data-definition code, not executable logic.

**Important symbols/configuration visible in this chunk:**
- **Power gating / PGFSM:** `PIPE[0-5]_PG_*`, `DC_PGFSM_*`, `DC_PGCNTL_STATUS_REG_*` describe per-pipe power-force, gate, FSM status, and DC power-gating control.
- **Backlight / ABM:** `BL1_PWM_*`, `DC_ABM1_*`, `ABM_TEST_DEBUG_*` cover adaptive backlight management, histogram/luma stats, sample rates, ACE thresholds/slopes, register locks, and debug paths.
- **CRTC / timing engine:** Large block of `CRTC_*` fields defines horizontal/vertical totals, blank/sync timing, stereo/3D, snapshots, test patterns, CRC windows, interrupts, double-buffering, update locks, and timing-sync/GSL logic.
- **DAC / analog output:** `DAC_*` fields control source selection, CRC, autodetect, force output, powerdown, comparator, FIFO status, and debug.
- **Perf counters / perf monitor:** `PERFCOUNTER_*`, `PERFMON_*` define event selection, counter state, interrupts, and readback.
- **Clock generation / DCCG:** `REFCLK_CNTL`, `DPREFCLK_CNTL`, `DCCG_*`, `DISPCLK_*`, `DENTIST_DISPCLK_CNTL`, `PIXCLK*_RESYNC_CNTL`, `CRTC*_PIXEL_RATE_CNTL`, `DP_DTO*`, `DCCG_AUDIO_DTO*` describe clock gating, resets, divisors, DTOs, perf monitoring, and frequency ramping.
- **Display memory/fabric interfaces:** `DMIF_*`, `MCIF_*`, `DCI_*`, `RBBMIF_*` cover arbitration, VMID routing, urgency overrides, buffer allocation, underflow/NACK status, memory power control, and soft reset.
- **Output PHY / links / GPIO:** `UNIPHY[A-G]_*`, `UNIPHY_IMPCAL_*`, `AUX[P/N]_IMPCAL`, `DCIO_*`, `DC_GPIO_*`, `PHY_AUX_CNTL`, `DVO_*`, `LVTMA_*` define lane polarity/xbar, impedance calibration, link enable, AUX/DDC/HPD pads, GPIO muxing, DVO drive strength, and LVTM power sequencing.

**Dependencies and integration role:**
- Header-only, with only an include guard visible. No functions or types.
- Meant to pair with register-address headers for the same ASIC family; driver code combines these masks/shifts with MMIO read/write helpers and field-pack/extract idioms.
- This file is effectively part of the hardware programming interface for the AMD display engine. Incorrect values here would corrupt register programming across DRM display, power, timing, and PHY paths.

**Risks:**
- No type safety or semantic validation: callers can mix unrelated fields/registers.
- Heavy repetition across pipes/CRTCs/links invites copy/paste or generation errors that are hard to spot in review.
- Many `*_LOCK`, `*_UPDATE_PENDING`, power-state, and calibration fields are sequencing-sensitive; misuse in driver code can cause display hangs, link failures, or silent misconfiguration.
- `*_RESERVED*` macros expose raw vendor-reserved fields; touching them outside vetted code is high-risk.
- This chunk ends mid-definition (`UNIPHY_MACRO...`), so any conclusions apply only to the visible portion.

**Study notes:**
- Treat this as a register schema: names encode subsystem, register, field, and operation width.
- Common usage pattern is `(value & MASK) >> SHIFT` for reads and `(field << SHIFT) & MASK` for writes.
- Grouping is by hardware block, so it is useful to read alongside the corresponding display pipeline code paths: power gating, ABM/backlight, CRTC timing, clock generation, memory fetch/arbitration, then output PHY/GPIO.
- Repeated families such as `PIPEn`, `CRTCn`, `DP_DTOn`, `UNIPHY[A-G]`, `DC_GPIO_DDCn` reflect per-instance register layouts and are useful anchors when mapping driver code to hardware blocks.

### Chunk 2: `chunk-870944bf16da-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h` (partial chunk)

This chunk is a generated bitfield-definition header for AMD DCE 10.0 display hardware. It does not implement logic; it supplies `#define` constants of the form `REG__FIELD_MASK` and `REG__FIELD__SHIFT` so driver code can pack/unpack MMIO register fields reliably at compile time.

Important visible symbol groups:
- Large reserved-field blocks such as `UNIPHY_MACRO_CNTL_RESERVED*`, `DCRX_PHY_MACRO_CNTL_RESERVED*`, and `DPHY_MACRO_CNTL_RESERVED*`, all exposing full-width `0xffffffff` masks. These indicate raw/undocumented or intentionally opaque register space.
- Graphics plane control: `GRPH_*` covers enablement, tiling/format (`GRPH_CONTROL`), surface addresses, pitch, update/flip state, interrupt status, compression, stereo sync, and XDMA underflow detection.
- Overlay plane control: `OVL_*` mirrors much of the graphics-plane surface/update machinery, including stereo-flip handling and scaler edge-pixel configuration.
- Color pipeline blocks: `INPUT_GAMMA_CONTROL`, `PRESCALE_*`, `INPUT_CSC_*`, `OUTPUT_CSC_*`, `COMM_MATRIX*`, `DENORM_CONTROL`, `OUT_CLAMP_CONTROL_*`, `DEGAMMA_CONTROL`, `GAMUT_REMAP_*`, `REGAMMA_*`, and `DC_LUT_*` define programmable color transforms, LUT formats, and piecewise-linear gamma tables.
- Cursor/display composition: `CUR_*`, `KEY_*`, `ALPHA_CONTROL`, and `DCP_SPATIAL_DITHER_CNTL` define cursor fetch/position/state, color keying, blending, and dithering.
- Digital output path: `DIG_FE_CNTL`, `DIG_BE_CNTL`, `TMDS_*`, `HDMI_*`, `AFMT_*`, `LVDS_*`, and `DIG_LANE_ENABLE` cover front-end/back-end muxing, TMDS/HDMI packetization, audio infoframes, ACR, random/test patterns, LVDS formatting, and lane enablement.
- Embedded microcontroller/control plane: `DMCU_*`, `MASTER_COMM_*`, `SLAVE_COMM_*`, and `DMCU_PERFMON_*` define reset/fw RAM access, host/uC interrupt routing, comm-port mailboxes, and a very large performance-monitor interrupt matrix.

Dependencies and integration role:
- These constants depend on companion register-address headers and the driver’s register-field helper macros/functions elsewhere in the AMD DRM stack; by themselves they only describe field layout, not register location.
- They are ABI-relevant at the hardware interface level: any code programming display planes, HDMI/TMDS output, LUTs, cursor state, or the DMCU must use these exact masks/shifts to avoid misprogramming MMIO registers.

Risks visible in this chunk:
- Many names end in patterns like `_MASK_MASK` or pair `*_OCCURRED`/`*_CLEAR` on the same bit, which is mechanically correct for hardware semantics but easy to misuse in hand-written code.
- The repeated `RESERVED*` full-width fields invite accidental raw writes; they should generally be treated as opaque unless a caller has hardware-specific knowledge.
- Address fields are split across low/high registers (`*_ADDRESS` plus `*_ADDRESS_HIGH`), so callers must assemble them carefully.
- This is only a partial chunk: field definitions are present, but register offsets, enums for field values, and any usage sites are not visible here.

Study notes:
- Read this header as a hardware schema, not an algorithmic file.
- The most useful way to study it is by subsystem: plane fetch (`GRPH_`/`OVL_`), color pipeline (`CSC`/`LUT`/`REGAMMA`), output transport (`DIG`/`TMDS`/`HDMI`/`AFMT`), then DMCU control.
- When tracing driver behavior, search for writes that combine these macros with register-offset headers; that is where the actual programming model appears.

### Chunk 3: `chunk-870944bf16da-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h` (chunk 3/5)

This chunk is a generated-style bitfield mask header for AMD DCE 10.0 display hardware. It contains only `#define` macros of the form `REG__FIELD_MASK` and `REG__FIELD__SHIFT`, used to pack/unpack MMIO register fields. No executable logic appears here; the value is in the register layout contract.

Visible macro families cluster by subsystem:
- `DMCU_PERFMON_INTERRUPT_*`: per-block performance-monitor interrupt routing to uC, XIRQ, and host for `DCI`, `DCO`, `DCCG`, `DCFE0..5`, `WB`, `DCRX`, `DCFEV`, including per-counter and `*_COUNTER_OFF_*` bits.
- `DMCU_DPRX_*`: DisplayPort receiver interrupt status, clear, uC enable, and XIRQ selection for stream/PHY/AUX events such as `MSA_RECEIVED`, `VBID...TOGGLED`, `VERTICAL_INT*`, symbol/training/deskw FIFO errors, and AUX message timeouts.
- `DP_*` / `AUX_*`: DisplayPort link, pixel format, MSA, secondary packet, MST/MSE, PHY test/CRC/training, AUX SW/LS/GTC-sync control/status/data, and debug registers.
- `DVO_*`, `FBC_*`, `FMT_*`, `LB_*`, `LBV_*`, `MVP_*`, `SCL_*`, `SCLV_*`, `COL_MAN_*`, `UNP_*`, `VGA_*`, `PLL_*`: masks for output formatting, frame-buffer compression, line-buffer/scaler blocks, color management/gamma CSC, graphics surface setup, legacy VGA registers, and PLL control.

Important patterns/configuration:
- Every field has paired `MASK` and `SHIFT`; consumers are expected to apply `(value & MASK) >> SHIFT` and `(field << SHIFT) & MASK`.
- Interrupt-related registers usually appear in triples/quads: `STATUS`/`CLEAR`, `TO_UC_EN`, `XIRQ_IRQ_SEL`, and `TO_HOST_EN`.
- Several fields reuse the same bit position for status and clear/ack semantics, e.g. `..._OCCURRED_MASK` and `..._CLEAR_MASK`; callers must know whether the register is read-only status or write-1-to-clear.
- The header mixes modern display-pipeline blocks with VGA-era CRTC/SEQ/GRA/ATTR definitions, so the file spans both new and legacy display programming surfaces.

Dependencies and integration role:
- These macros are not standalone; they are meant to be consumed by code that already knows the target register address and performs MMIO reads/writes.
- Integration is likely register-programming code for the AMD DRM display engine, especially DP/AUX bring-up, interrupt routing, scaler/color pipeline programming, surface programming, and legacy VGA compatibility paths.
- Because this is a mask-only header, semantic meaning often depends on companion register-address definitions and hardware programming sequences not visible in the chunk.

Risks:
- High risk of misuse from confusing similarly named families such as `*_TO_UC_EN_*`, `*_XIRQ_IRQ_SEL*`, and `*_TO_HOST_EN_*`.
- Variant lock-in: names are explicitly `dce_10_0`; using them against another ASIC revision could silently program wrong bits.
- Generated headers are grep-heavy and repetitive; wrong register-family selection is an easy maintenance error.
- Some macros indicate overlapping operational states, pending bits, and ack bits; ordering bugs in caller code would not be detectable from this header alone.

Study notes:
- Read by subsystem, not linearly: DP/AUX, then FMT/LB/SCL/COL_MAN, then `UNP_GRPH_*`, then VGA/PLL.
- Treat `*_UPDATE_PENDING`, `*_UPDATE_TAKEN`, `*_LOCK` fields as atomic-update handshake points in display programming.
- For DP/AUX, map each register family to a lifecycle: status, enable, route, debug.
- For legacy VGA blocks, the naming mirrors classic VGA register groups (`SEQ`, `CRTC`, `GRA`, `ATTR`), which helps cross-reference old VGA programming docs.

### Chunk 4: `chunk-870944bf16da-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`

Partial view of an ASIC register field-definition header for AMD DCE 10 display hardware. This chunk is entirely preprocessor data: `#define` pairs for bit `MASK` and `SHIFT`, used to pack/unpack MMIO register fields without hard-coded literals in driver logic. It is effectively part of the driver-to-hardware ABI surface: the numeric values here must exactly match the silicon register layout.

Important symbol families visible in this chunk:
- `PLL_*`, `VGA*_PPLL_*`, `DISPPLL_*`, `PPLL_*`: pixel/display PLL programming, lock detection, analog tuning, divider updates, and debug/readback.
- `UNIPHY_*`, `UNIPHY_TMDP_*`, `UNIPHY_PLL_*`: display PHY and transmitter tuning, including pre-emphasis, voltage swing, impedance calibration, spread-spectrum, BIST, and link test controls.
- `DPG_*`: display pipe arbitration, urgency/stutter/NB P-state/DPM watermarks; these are performance and power-management knobs.
- `AZALIA_*`, `GLOBAL_*`, `CORB_*`, `RIRB_*`, `OUTPUT_STREAM_DESCRIPTOR_*`: HD Audio controller, codec, stream-descriptor, DMA ring, and HDMI/DP audio sink capability fields.
- `BLND_*`, `WB_*`, `CNV_*`, `DCFE*`, `DC_HPD_*`, `DISP_INTERRUPT_STATUS*`: display blender, writeback/conversion, frontend clock/reset, hotplug detect, and interrupt-status plumbing.

Dependencies and integration role:
- This header depends on companion register-offset headers and on driver helpers/macros that apply `MASK`/`SHIFT` when reading or writing registers.
- It is meant to be included by low-level DRM/AMDGPU display code, especially clock, PHY, audio, HPD, writeback, and interrupt handling paths.
- The naming convention is systematic: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, which strongly suggests generated source from hardware register descriptions rather than handwritten code.

Risks and caveats:
- No type safety or semantic validation: callers can still write illegal bit combinations even when using the right macros.
- The header is extremely large and repetitive, so wrong-family macro selection is an easy maintenance bug, especially between near-duplicate `AZALIA_F0_*` and `AZALIA_F2_*` symbols or similarly named PLL blocks.
- Any mismatch between this header and the actual ASIC stepping would silently program wrong hardware bits.
- This is only a chunk; the file is truncated mid-definition (`DISP_INTERRUPT_STATUS_CONTINUE5__CRTC6_FORCE_COUNT_NOW_INTERRUPT_MASK...`), so include structure, guards, and remaining register groups are not visible here.

Study notes:
- Treat this file as a field dictionary, not logic.
- When tracing driver behavior, group symbols by hardware block first: PLL/PHY, DPG, Azalia, blender/writeback, HPD/interrupts.
- For code using these macros, look for the common pattern `(value << ...__SHIFT) & ...__MASK` on writes and `(reg & ...__MASK) >> ...__SHIFT` on reads.
- The duplicated F0/F2 Azalia sections likely correspond to different codec/function/end-point register spaces; that distinction matters when mapping call sites.

### Chunk 5: `chunk-870944bf16da-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`

This chunk is the tail of an ASIC-specific register bitfield header for AMD DCE 10.0 display hardware. It contains only `#define` macros naming bit `MASK` and `SHIFT` values for MMIO registers; there is no executable logic here. Its purpose is to let driver code perform register packing/unpacking without hardcoding literals.

Important visible symbol groups:
- `DISP_INTERRUPT_STATUS_CONTINUE5` through `CONTINUE9`: chained display interrupt-status bitfields for CRTC vertical/event interrupts, DP fast-training/stream-disable events, HPD/AUX events, and multiple perfmon sources. The `...CONTINUE6/7/8/9_MASK` bits indicate register-bank continuation.
- `DCO_*`: display-controller-object power, clock, reset, stereo-sync, debug, and power-management controls. Notable areas are `DCO_MEM_PWR_STATUS/CTRL`, `DCO_CLK_CNTL`, `DCO_CLK_RAMP_CNTL`, `DCO_SOFT_RESET`, and `DIG_SOFT_RESET`.
- `DPDBG_*`: DisplayPort debug enable/config and overflow interrupt status.
- `DC_I2C_*`: the main display I2C/DDC engine interface, covering arbitration, interrupt control, SW/HW status, DDC1-6 and VGA setup/speed/status, EDID detect, read-request interrupts, transactions, and data staging.
- `GENERIC_I2C_*`: a second, more generic I2C block with similar control/status/transaction/data/pin-debug fields.
- `XDMA_*`: XDMA client/master/slave, clock-gating, power, perf, tiling, PCIe/memory client config, urgent/NACK status, channel/cache/surface programming, and debug registers.

Dependencies and integration role:
- This header is meant to be included by low-level AMDGPU/DRM register programming code that already knows the register addresses and uses MMIO read/modify/write helpers.
- The naming scheme implies pairing with separate register-offset headers and shared macros/helpers for field extraction/composition.
- Repetition across `DC_I2C_DDC1..6` and `XDMA_*` blocks suggests generated hardware-description output rather than hand-maintained logic.

Risks:
- This is ASIC-generation-specific data; using it with the wrong DCE/IP block would silently program wrong bits.
- Many fields are multi-bit enums, not booleans (`*_PRESCALE`, `*_STATE`, `*_COUNT`, tiling/config fields), so callers must mask and shift correctly.
- Interrupt/status fields often mix status, mask, and ack bits in one register family; incorrect write semantics could lose events.
- Because this is only a partial file view, register addresses and any comments describing legal enum values are not visible here.

Study notes:
- Read by prefix: `DISP_INTERRUPT_STATUS_*`, `DCO_*`, `DC_I2C_*`, `GENERIC_I2C_*`, `XDMA_*`; each prefix maps to one hardware block.
- The `MASK`/`SHIFT` pairing is consistent enough to generate helper expressions like `(value & MASK) >> SHIFT` and `(field << SHIFT) & MASK`.
- The DDC blocks are nearly templated copies per channel; compare one channel carefully, then generalize.
- `XDMA_*` is the densest part of this chunk and appears relevant to surface movement, cache/pitch/tiling, urgent control, and PCIe/memory error handling.
