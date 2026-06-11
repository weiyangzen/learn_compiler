# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h/chunk-af4c2c33204b-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h/chunk-af4c2c33204b-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h/chunk-af4c2c33204b-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h/chunk-af4c2c33204b-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h/chunk-af4c2c33204b-00005-of-00006_research.md` |
| 6 | 1310720-1408345 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h/chunk-af4c2c33204b-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-af4c2c33204b-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

**Purpose:** Partial generated register-offset header for AMD DCN 1.0 display hardware. It exports `#define` constants mapping logical register names to MMIO word offsets plus a paired `*_BASE_IDX`, grouped by hardware address block. There is no executable logic here; the file is part of the register-description layer that other driver code uses to program display, audio, hub, power, and timing hardware.

**Important symbols / configuration visible in this chunk:**
- Include guard: `_dcn_1_0_OFFSET_HEADER`.
- Naming pattern: almost every register has `mm<NAME>` and `mm<NAME>_BASE_IDX`.
  - Example: `mmCORB_WRITE_POINTER 0x0000`, `mmCORB_WRITE_POINTER_BASE_IDX 0`.
  - `BASE_IDX` varies by block (`0`, `1`, `2`) and appears to identify the register aperture/indexing domain used by callers.
- The file is organized by commented `addressBlock` and `base address` sections, which are the real structure of the header.
- Major visible register families:
  - **HDA / Azalia audio**: `mmCORB_*`, `mmRIRB_*`, `mmAZSTREAM[0-7]_...`, `mmAZALIA_*`, `mmAZF0STREAM*`, `mmAZF0ENDPOINT*`, `mmAZF0INPUTENDPOINT*`, root codec registers like `mmAZALIA_F0_CODEC_*`.
  - **Legacy VGA / VGAIF**: `mmVGA_*`, `mmD[1-6]VGA_CONTROL`, `mmMCIF_*`, plus legacy indexed aliases like `mmCRTC8_IDX`, `mmSEQ8_DATA`, `mmDAC_*`.
  - **DCCG / clocks / DTOs**: `mmPHYPLL*`, `mmDP_DTO*`, `mmDCCG_AUDIO_DTO*`, `mmDISPCLK_*`, `mmDCFCLK_CNTL`, `mmAVSYNC_COUNTER_*`.
  - **Perf counters**: repeated `mmDC_PERFMON[0-8]_*` blocks for different IPs.
  - **DMU / DMCU / power gating**: `mmDOMAIN*_PG_*`, `mmDMCU_*`, `mmDMU_*`, interrupt/status blocks.
  - **Writeback / scaler / MCIF WB**: `mmCNV[0-1]_*`, `mmWBSCL[0-1]_*`, `mmMCIF_WB[0-1]_*`.
  - **DCHUBBUB / HUBP / HUBPREQ / HUBPRET / cursor**: arbitration/watermark registers, VM aperture/page-table registers, surface address/flip registers, cursor registers.

**Dependencies and integration role:**
- This header is self-contained in the chunk shown: only comments, the include guard, and macro definitions.
- Its consumers are driver code paths that need stable symbolic names for register programming; the block comments and offset tables are the ABI between hardware documentation/generation tooling and low-level MMIO code.
- Register duplication is intentional in places: multiple symbolic names share the same offset because a single indexed port is reused for different logical views (`mmCRTC8_IDX` and `mmCRTC8_DATA`, `mmATTRDW/mmATTRX/mmATTRDR`, etc.).

**Risks / maintenance concerns:**
- High risk of silent hardware breakage if any offset or `BASE_IDX` is wrong; there is no type safety or runtime validation in this layer.
- Alias-heavy regions can be confusing: same numeric offset can represent different access semantics depending on programming sequence.
- Repetitive per-instance blocks (`AZSTREAM0..7`, `HUBP0..1`, `MCIF_WB0..1`) invite copy/paste or generation drift issues.
- This chunk is truncated mid-definition (`mmHUBPREQ1_DST_AFTER_SCALER` area), so any review must treat it as incomplete.

**Study notes:**
- Read this file by hardware block, not linearly. The `addressBlock` comments are the useful map.
- Separate “transport” registers from “content” registers:
  - transport/control: clocking, power, interrupt, DMA, arbitration, VM/aperture;
  - content/pipeline: surface addresses, viewport dimensions, scaler coefficients, cursor, writeback conversion.
- The most reusable pattern in this chunk is: instance-prefixed register families with identical layouts shifted by base address.
- For downstream code reading, focus first on:
  - HDA/Azalia stream and controller registers if studying display-audio,
  - `DCCG_*`/`PHYPLL*`/`DTO*` if studying clock generation,
  - `DCHUBBUB_*` and `HUBPREQ*` if studying memory request scheduling and VM/surface programming.

### Chunk 2: `chunk-af4c2c33204b-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

This chunk is a generated-style MMIO register offset header for AMD DCN 1.0 display hardware. It contains only `#define` constants mapping symbolic register names to numeric offsets, grouped by hardware `addressBlock` comments and repeated per pipeline instance. Its purpose is to give DRM/AMDGPU display code stable symbolic names for programming HUBP/HUBPREQ/HUBPRET, cursor, DPP, scaler, color-management, and perfmon registers.

Important visible symbol families:
- `mmHUBPREQ1/2/3_*`: hub prefetch/request registers for display pipe instances 1-3. Visible groups include surface addresses, meta addresses, flip/frame pacing, TTU/QoS, VM aperture/page-table/context registers, blanking/destination geometry, vblank/nominal timing parameters, cursor settings, and memory power control/status.
- `mmHUBPRET1/2/3_*`: hubp “read line” / prefetch-return control and interrupt/status registers.
- `mmCURSOR1/2/3_*`: per-pipe hardware cursor control, surface address, size, position, hotspot, stereo, and power registers.
- `mmHUBP2/3_*`: HUBP front-end surface/viewport/request-size/clock/debug registers for additional pipes.
- `mmDPP_TOP0/1/2/3_*`, `mmCNVC_CFG*`, `mmCNVC_CUR*`, `mmDSCL*`, `mmCM*`: DPP sub-blocks for display pipe processors, including pixel-format conversion, cursor color conversion, scaler coefficients/mode/line buffer, and a very large color-management block with CSC matrices, gamut remap, input/output gamma LUTs, HDR multiplier, range clamp, denorm control, and CM memory power controls.
- `mmDC_PERFMON9` through `mmDC_PERFMON14`: perf counter/control blocks attached to HUBP/DPP instances.
- Every register also has a companion `*_BASE_IDX` define, uniformly `2` in this chunk, suggesting the register accessor layer uses both offset and index metadata.

Configuration/layout notes:
- `// addressBlock:` and `// base address:` comments are the main structural metadata. The numeric register values are absolute block-relative offsets used by the driver; the comments document the originating hardware block instance.
- Instance numbering is systematic: `HUBPREQ2`, `CURSOR3`, `DPP_TOP1`, `CM2`, etc. Much of the file is templated repetition with different numeric offsets.
- The chunk begins mid-line (`fine mmHUBPREQ1_DST_AFTER_SCALER_BASE_IDX 2`), so this is clearly a partial view rather than a complete header.

Dependencies and integration role:
- This header depends only on the C preprocessor, but it is meant to be included by low-level AMD display driver code that performs register read/write programming against DCN 1.0 hardware.
- It acts as ABI-adjacent hardware description data: changing values or names would directly affect register programming correctness.
- The large `CM*` and `DSCL*` groups indicate this header supports color pipeline, scaling, and timing programming paths, while `VM_*` and surface address registers support scanout memory mapping and flips.

Risks:
- This file appears machine-generated and highly repetitive; the primary risk is silent misuse of the wrong instance/block define rather than algorithmic bugs.
- Repeated misspellings like `PREFETCH_SETTINS` and `CURSOR_SETTINS` are part of the exported symbol surface here; consumers must use the exact typoed names.
- Because only offsets are present, correct use depends on external knowledge of field masks/shifts and block selection; offset-only mistakes can compile cleanly but program the wrong register.
- Power-control/status registers are interleaved through multiple blocks, so sequencing bugs in consumers are plausible even though not visible here.

Study notes:
- Read this header as a register map, not logic. The useful approach is to track by block family (`HUBPREQ`, `DSCL`, `CM`) and by pipe index.
- The most semantically rich part of this chunk is the `CM*` region: it exposes the full color pipeline stages in register form, including matrix transforms, LUT programming, HDR multiplier, clamp, and output control.
- For scanout/flip paths, the core registers to anchor on are the `DCSURF_*ADDRESS*`, `SURFACE_CONTROL`, `FLIP_CONTROL*`, `SURFACE_INUSE*`, and `VM_CONTEXT0_*` families.
- For scaling paths, focus on `DSCL*_SCL_*`, `RECOUT_*`, `MPC_SIZE`, and line-buffer/power-control registers.

### Chunk 3: `chunk-af4c2c33204b-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

Partial-view register-offset header for AMD DCN 1.0 display hardware. This chunk is entirely preprocessor data: `#define` constants mapping symbolic register names to MMIO offsets, plus matching `*_BASE_IDX` selectors. The visible range covers display composition, output formatting, timing generation, display I/O, and monitoring blocks.

- Purpose: provide stable register-address symbols for low-level DRM/AMDGPU display code. The `addressBlock` comments and `base address` annotations segment the register map by IP block and instance.
- Important symbols/configuration:
  - `mmMPCC[0-3]_...`: Multi-Plane Compositor/Combiner control, source selection, offsets, background color, stall/status.
  - `mmMPC_*`, `mmADR_*`, `mmCUR*_*`: MPC global config, CRC/perfmon, and vupdate lock coordination.
  - `mmABM[0-1]_...`: adaptive backlight management, PWM, ACE, histogram/luma statistics, brightness locks.
  - `mmFMT[0-5]_...`, `mmOPPBUF[0-5]_...`, `mmOPP_PIPE[0-5]_...`, `mmOPP_PIPE_CRC[0-5]_...`: output pixel processor formatting, dither/clamp, stereo/420 mapping, pipe buffer/CRC.
  - `mmODM[0-5]_...`, `mmOTG[0-5]_...`, `mmOPTC_*`: output data merger and timing-generator programming. OTG blocks expose full timing/control state: totals, blank/sync windows, interrupts, CRC windows, test pattern, stereo, DRR, global sync, update locks.
  - `mmDAC_*`, `mmDC_I2C_*`, `mmGENERIC_I2C_*`, `mmHPD[0-5]_*`, `mmDP_AUX[0-1]_*`: physical-output and sideband I/O control for DAC, DDC/I2C, hotplug detect, and DisplayPort AUX.
  - `mmDC_PERFMON15..19_*`: perf-counter/perfmon register groups attached to several display subsystems.
  - Nearly every visible symbol has `*_BASE_IDX 2`; driver code likely pairs the offset with this index when selecting the register aperture/bank.
- Dependencies: no code-level dependencies in the chunk beyond the C preprocessor, but these names are clearly designed to be consumed with companion bitfield/mask headers and MMIO read/write helpers elsewhere in the AMD display stack. The repeated naming/instance patterns imply generated output from an ASIC register database.
- Integration role: this is ABI-critical hardware-description data. Higher-level display pipeline code uses these numeric constants to program planes, compositors, output pipes, timing generators, backlight control, connector probing, and debug/perf capture. The replicated instance groups (`0..5`) mirror the hardware’s multiple pipes/links.
- Risks:
  - Numeric correctness is everything; a single wrong offset or wrong instance suffix would silently target the wrong register.
  - Heavy repetition across `FMT/OTG/HPD/AUX` instances makes copy/paste or generation drift hard to spot in review.
  - The file is partial here; `DP_AUX1` is truncated, so conclusions should stop at visible symbols only.
  - `BASE_IDX` uniformity may hide important bank-selection assumptions if reused across different ASIC generations.
- Study notes:
  - Read the file by `addressBlock` comments, not linearly; each block maps to a hardware functional unit.
  - The repeated per-instance layouts are useful for learning hardware topology and stride patterns.
  - OTG sections are the richest part of this chunk and likely central for understanding scanout timing, interrupts, CRC capture, and dynamic refresh behavior.
  - Perfmon groups suggest that display-block instrumentation is first-class and likely referenced by debug or profiling paths.

### Chunk 4: `chunk-af4c2c33204b-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

This chunk is a register-offset definition table for DCN 1.0 display hardware. It is declarative only: `#define` macros map symbolic register names to MMIO offsets, with companion `*_BASE_IDX` macros. The visible portion covers DisplayPort AUX engines, DIG front/back-end and HDMI/AFMT blocks, DP link/PHY/secondary-packet blocks, and shared DCIO/UNIPHY/backlight control registers.

Important symbols and structure:
- `mmDP_AUX{2..6}_*` plus trailing `DP_AUX1_*`: AUX channel control/status/data/DPHY/GTC-sync registers for multiple AUX instances.
- `mmDIG{0..6}_*`: per-DIG output blocks with FE/BE control, HDMI packetization, AFMT audio/infoframe/CRC state, TMDS control, lane enable, and versioning.
- `mmDP{0..6}_*`: per-DP encoder/link blocks with link control, pixel format/MSA/timing, DPHY training/scrambling/CRC, fast training, secondary packet framing/audio timestamping, MSE/MSO/DSC, and DB/VBID misc control.
- `mmDC_*`, `mmUNIPHY*_*`, `mmBL_PWM_*`, `mmDCIO_*`: shared DCIO fabric, reference clocks, PHY channel crossbar/link control, LVTM/backlight power sequencing, impedance calibration, semaphores, and USB-C flip selection.
- `// addressBlock:` and `// base address:` comments document grouping and per-instance base regions; offsets inside each repeated block advance in highly regular patterns.

Dependencies and integration role:
- This header is consumed by low-level AMD DRM/display code that performs register programming; by itself it provides names and numeric offsets only.
- It likely pairs with separate bitfield/mask headers and register access helpers; this file does not define field layouts or accessors.
- The repeated `*_BASE_IDX 2` values suggest an external register-addressing macro or table layout expects both an offset and a base-index selector.

Risks:
- The file appears machine-generated; manual edits are high risk because correctness depends on exact numeric continuity across many replicated instances.
- Repetition makes copy/paste or regeneration mistakes hard to spot; a single bad offset would silently target the wrong hardware register.
- This chunk is partial: it starts mid-definition and ends with a truncated `mmDC_GPIO_GENERIC_MASK`, so any study or validation needs neighboring chunks for full block boundaries.
- Comments such as `base address: 0x400` are descriptive only; consumers use the `#define` values, so comment/value drift would be misleading.

Study notes:
- Read it by subsystem, not linearly: AUX, DIG/HDMI/AFMT, DP link/PHY, then DCIO/shared PHY.
- The per-instance strides are consistent (`DIG0` to `DIG1`, `DP0` to `DP1`, etc.), which is useful for sanity-checking generated tables.
- `DIGx` and `DPx` blocks expose the display pipeline layering clearly: generic digital output/HDMI audio formatting on one side, DisplayPort link training and packet transport on the other.
- The shared DCIO section is where board-level routing/power/PHY calibration concerns surface, especially `UNIPHY*`, `IMPCAL`, backlight PWM, semaphores, and USB-C orientation selection.

### Chunk 5: `chunk-af4c2c33204b-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

This chunk is a register-offset map for AMD DCN 1.0 display hardware. It contains only preprocessor constants: `mm*` macros for MMIO-style register offsets and `ix*` macros for indexed register spaces. The file’s role is ABI-like: driver code uses these symbolic offsets when programming display GPIO, PHY/PLL blocks, VGA legacy registers, ZCAL, and Azalia/HD-audio sideband registers.

Important symbols and layout visible here:
- DC GPIO block around `0x28c8`-`0x291a`: `mmDC_GPIO_*` covers generic GPIO, DVO data, `DDC1`-`DDC6`, `DDCVGA`, `SYNCA`, `GENLK`, `HPD`, `PWRSEQ`, I2C pad, I2S/SPDIF, AUX control, pullups, and pad strengths. These are the control points for display connector sideband lines.
- PHY/AUX/DVO support: `mmPHY_AUX_CNTL`, `mmDVO_*`, `mmDC_GPIO_AUX_CTRL_*`, `mmDC_GPIO_RXEN`, `mmDC_GPIO_PULLUPEN` expose low-level electrical/control registers tied to display link bring-up.
- UNIPHY / COMBOPHY banks 0-3: repeated families such as `mmDCIO_UNIPHY{0..3}_UNIPHY_MACRO_CNTL_RESERVED*`, `mmDC_COMBOPHYCMREGS{0..3}_COMMON_*`, `mmDC_COMBOPHYTXREGS{0..3}_*LANE{0..3}`, and `mmDC_COMBOPHYPLLREGS{0..3}_*`. The repeated base addresses (`0x0`, `0x360`, `0x6c0`, `0xa20`) show a banked hardware layout for four PHY instances.
- ZCAL and comparator control: `mmZCAL_MACRO_CNTL_RESERVED*`, `mmCOMP_EN_CTL`, `mmCOMP_EN_DFX`, `mmZCAL_FUSES`.
- Legacy VGA indexed registers: `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`.
- Azalia/HD-audio indexed spaces: `ixAZALIA_F2_CODEC_*`, `ixAUDIO_DESCRIPTOR*`, sink info indices, CRC result indices, and input endpoint indices. These appear tied to HDMI/DP audio codec programming and capability discovery.

Dependencies and integration:
- This header depends on consumers having register read/write helpers that know whether a symbol is direct MMIO (`mm*`) or an indexed register (`ix*`).
- The `_BASE_IDX` companions are uniformly `2` in this chunk, so calling code likely combines the offset with an external base-address table for the DCN block.
- It is meant to pair with other generated ASIC-reg headers not shown here, especially bitfield/shift/mask definitions; this file gives addresses, not field encodings.

Risks and sharp edges:
- Many ranges are `RESERVED*`; they are named but semantically opaque here. Writing them without matching hardware documentation is high risk.
- Several namespaces alias the same numeric offsets under different block comments, especially UNIPHY vs COMBOPHY views. Correct interpretation depends on which hardware block the caller is targeting.
- This is effectively hardware ABI. Any wrong constant, wrong bank selection, or wrong indirect-index path can break link training, hotplug, DDC/I2C, or audio.
- The chunk ends mid-definition (`ixAZALIA_F2_CODEC_INPUT_PIN_CONTROL_RESPONSE_CO...`), so the audio input endpoint table is incomplete in this view.

Study notes:
- Read this as a generated address catalog, not hand-written logic.
- The repeated COMBOPHY patterns are useful: each PHY bank has common regs, per-lane TX regs for lanes 0-3, then PLL regs.
- GPIO naming hints at subsystem mapping: `DDC*` for display I2C, `HPD` for hotplug detect, `AUX` for DisplayPort AUX, `I2S_SPDIF` for audio pins.
- For any real debugging, pair these offsets with the matching field-definition header and the driver code that selects the correct bank/base.

### Chunk 6: `chunk-af4c2c33204b-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

This chunk is the tail of a generated register-offset header for DCN 1.0 display/audio hardware. It does not implement logic; it defines `#define` constants mapping symbolic register names to numeric indexed offsets, mainly for the Azalia/HDA audio codec path attached to the display engine.

Important visible symbol groups:
- `ixAZALIA_F2_CODEC_*`: codec root/function/input-pin registers such as vendor/device ID, power state, stream formats, channel allocation, HBR, LPIB, and configuration defaults.
- `ixAZF0STREAM{0..15}_*`: 16 stream blocks, each exposing the same five counters/controls for FIFO sizing and latency/request accounting.
- `ixAZF0ENDPOINT{0..7}_*`: 8 output endpoint blocks with repeated converter and pin-control registers, including format, stream ID, digital converter control, audio descriptors `0..13`, sink info, hot-plug, channel status overrides, LPIB, coding type, and audio interrupt status.
- `ixAZF0INPUTENDPOINT{0..7}_*`: 8 input endpoint blocks with analogous input-converter/input-pin controls, channel allocation, hot-plug, HBR, LPIB, input-status, and infoframe registers.

Dependencies and integration role:
- The header depends on callers using these constants with indexed MMIO/register-access helpers; the `addressBlock` comments and `base address: 0x0` markers imply these are per-block local indices, not standalone absolute addresses.
- It is ABI/hardware-contract relevant: correctness of these numeric values is critical because driver code will program hardware by symbolic name through these offsets.
- The repetition across stream/endpoint instances suggests downstream code can treat each block uniformly while selecting the correct instance-specific prefix.

Risks:
- This chunk begins mid-macro (`NFIGURATION_DEFAULT_3`), so it is a partial view; nearby context may define related constants or naming patterns.
- Heavy copy/repetition means a single bad constant or wrong endpoint prefix would silently target the wrong hardware register.
- There is no type safety or structure enforcement; all protection comes from naming discipline.
- Because block bases are shown as `0x0`, misuse is easy if caller code forgets the enclosing block/address-space selection.

Study notes:
- Read the file as a hardware register catalog, not algorithmic code.
- The repeated endpoint layouts are the main pattern: converter controls at low offsets, pin/audio capability blocks next, then sink/config/hotplug/LPIB/status controls.
- `LPIB`, `HBR`, `INFOFRAME`, `CHANNEL_ALLOCATION`, and `AUDIO_DESCRIPTOR*` are the most semantically important names in this chunk for tracing HDMI/DP audio behavior.
