# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Chunk count: 8

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h/chunk-98392a54e6dc-00001-of-00008_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h/chunk-98392a54e6dc-00002-of-00008_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h/chunk-98392a54e6dc-00003-of-00008_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h/chunk-98392a54e6dc-00004-of-00008_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h/chunk-98392a54e6dc-00005-of-00008_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h/chunk-98392a54e6dc-00006-of-00008_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h/chunk-98392a54e6dc-00007-of-00008_research.md` |
| 8 | 1835008-1872101 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h/chunk-98392a54e6dc-00008-of-00008_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-98392a54e6dc-00001-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

Purpose: this header is an ASIC-specific register offset table for AMD DCE 12.0 display hardware. It exposes preprocessor constants for MMIO register addresses, grouped by `addressBlock` comments, plus a companion `*_BASE_IDX` value that appears to select the register aperture/base among multiple hardware index spaces.

Important symbols/configuration:
- Every register is defined as `#define mm... <offset>` with a paired `#define mm..._BASE_IDX <n>`.
- Visible groups include:
  - Legacy VGA and display core control: `mmVGA_*`, `mmD1VGA_CONTROL`..`mmD6VGA_CONTROL`, `mmDCE_VERSION`, `mmDISP_INTERRUPT_STATUS*`.
  - Perf counters/monitors: `mmDC_PERFMON0_*`, `mmDC_PERFMON1_*`, `mmDC_PERFMON9_*`, `mmDC_PERFMON13_*`, `mmDCCG_PERFMON_*`.
  - Clocking/PLL: `mmPPLL_*`, `mmPHYPLL*`, `mmPIXCLK*`, `mmDP_DTO*`, `mmDENTIST_DISPCLK_CNTL`, `mmREFCLK_*`, `mmSYMCLK*`.
  - Memory/compression/power: `mmFBC_*`, `mmPIPE*_PG_*`, `mmDCI_MEM_PWR_*`, `mmDCO_MEM_PWR_*`, `mmDCCG_GATE_DISABLE_CNTL*`.
  - Writeback/capture/scaler: `mmMCIF_WB0_*`..`mmMCIF_WB2_*`, `mmCWB0_*`, `mmCWB1_*`, `mmWB_*`, `mmCNV_*`, `mmWBSCL_*`.
  - Display microcontroller and backlight: `mmDMCU_*`, `mmMASTER_COMM_*`, `mmSLAVE_COMM_*`, `mmBL1_PWM_*`, `mmDC_ABM1_*`.
  - Audio/display I/O: `mmAZALIA_*`, `mmDAC_*`, `mmDC_I2C_*`, `mmGENERIC_I2C_*`, `mmDC_GPIO_*`, `mmUNIPHY*`, `mmDCIO_*`.
  - DP receiver/PHY: `mmDPRX_AUX_*`, `mmDPRX_DPHY_*`, `mmDCRX_*`.
- The file uses dense aliasing: multiple symbolic names can share the same numeric offset, sometimes intentionally for indexed/data-port semantics (`mmCRTC8_IDX` and `mmCRTC8_DATA`) or different block apertures.

Dependencies:
- This header has no code-level dependencies beyond the preprocessor, but it is only useful together with register access helpers and companion bitfield/mask headers that interpret individual register fields.
- Consumers are likely low-level AMD display driver code that performs `readl/writel`-style access using these constants and the matching `BASE_IDX`.

Integration role:
- It is a hardware ABI description layer: driver code includes this header to bind symbolic register names to exact offsets for the DCE 12.0 generation.
- The `addressBlock` comments document the logical hardware sub-block behind each range, which helps map driver subsystems to register regions.
- Because values are compile-time macros, this file is part of the binary-tooling surface for any code generated or specialized per ASIC family.

Risks:
- No type safety or namespace isolation beyond macro naming; accidental misuse of an offset with the wrong base index is easy.
- Heavy aliasing means numeric equality does not imply semantic interchangeability.
- “Reserved” macro runs such as `mmPLL_MACRO_CNTL_RESERVED*`, `mmDPHY_MACRO_CNTL_RESERVED*`, and `mmDCRX_PHY_MACRO_CNTL_RESERVED*` suggest opaque/generated regions where intent is undocumented in this file.
- This chunk is truncated mid-definition (`mmDCRX_PHY_MACRO_CNTL_RESERVED16`), so it is not a complete view of the header.

Study notes:
- Read this file as a register map, not logic. The useful structure is the block grouping and naming prefixes.
- `BASE_IDX` appears as important as the offset; study both together.
- Prioritize prefixes matching the subsystem under investigation: `DMCU`, `AZALIA`, `MCIF_WB`, `DPRX_DPHY`, `DC_GPIO`, `PPLL`, `FBC`, `DMIF`.
- When tracing driver behavior, first identify the block prefix, then the address block section, then look for a separate mask/shift header for field meanings.

### Chunk 2: `chunk-98392a54e6dc-00002-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

Partial view of an AMD DCE 12.0 register-offset header. This chunk is declarative only: it assigns MMIO register names to numeric offsets and tags each with `*_BASE_IDX 2`, plus `addressBlock` comments that group registers by hardware block and show per-instance base-address spacing. It is likely auto-generated hardware-description input for display/audio driver code rather than handwritten logic.

Important visible symbol groups:
- `mmDCRX_PHY_MACRO_CNTL_RESERVED16` through `...379`: a long reserved DCRX PHY macro range. These exist for address map completeness, but names indicate “do not use” unless another spec defines them.
- Audio transport/control:
  - `mmI2S0_*`, `mmI2S1_*`, `mmSPDIF0_*`, `mmSPDIF1_*`
  - CRC/test helpers such as `mmI2S0_CRC_TEST_CNTL`, `mmSPDIF1_CRC_TEST_DATA`, `mmCRC_I2S_CONT_REPEAT_NUM`
  - `mmAZF0STREAM{0..15}_AZALIA_STREAM_{INDEX,DATA}`
  - `mmAZF0ENDPOINT{0..7}_AZALIA_F0_CODEC_ENDPOINT_{INDEX,DATA}`
  - `mmAZF0INPUTENDPOINT{0..7}_AZALIA_F0_CODEC_INPUT_ENDPOINT_{INDEX,DATA}`
- Display pipe 0/1 blocks, with repeated per-pipe layouts:
  - `DCP{0,1}`: graphics surface addresses, pitches, CSC, gamut remap, cursor, LUT/regamma, CRC, XDMA/underflow, stereo, page-table controls.
  - `LB{0,1}`: line-buffer format, vline/vblank counters, keyer, urgency/buffer status.
  - `DCFE{0,1}`: clock/reset/memory-power/flush control.
  - `DMIF_PG{0,1}`: arbitration, urgency, stutter, DVMM status.
  - `SCL{0,1}`: scaler coefficient RAM, filter ratios/init, viewport, overscan.
  - `BLND{0,1}`: blender control and update/underflow.
  - `CRTC{0,1}`: timing, sync, counters, interrupt controls, CRC windows, stereo, GSL/DRR.
  - `FMT{0,1}`: clamp, bit depth, dither seeds, CRC, stereo/420 formatting.
- `DC_PERFMON3_*` and `DC_PERFMON4_*`: display performance monitor counter/control registers.
- Start of `DCP2_*`: shows the same replicated pipe pattern continuing, but the chunk cuts off mid-block.

Dependencies and integration role:
- This header depends on surrounding AMDGPU/DRM code to perform MMIO reads/writes using these offsets.
- It pairs conceptually with mask/shift headers for field-level programming; this file provides addresses only.
- The repeated `0x800` spacing between pipe instances (`DCP0` to `DCP1`, `LB0` to `LB1`, etc.) is a key integration clue: higher-level code can often derive per-pipe programming patterns from one template plus instance-specific offsets.

Risks visible from the chunk:
- The `RESERVED*` registers are hazardous if touched without silicon documentation.
- Address-only macros have no type/field safety; mixing similar blocks (`DCP0` vs `DCP1`, `CRTC0` vs `FMT0`) is easy.
- Many features require coordinated programming across paired registers, e.g. low/high surface addresses, LUT index/data, CRC control/data, or CSC coefficient sets.
- Because this is a partial chunk, any conclusion about full block coverage or file structure beyond `DCP2` would be speculative.

Study notes:
- Treat this file as the register map backbone for DCE 12 display/audio programming.
- The fastest way to learn it is by block family: audio/Azalia, DCP, LB, DCFE, DMIF, SCL, BLND, CRTC, FMT.
- Repetition across instances is intentional; compare `DCP0_*` and `DCP1_*` to understand per-pipe symmetry.
- For actual behavior, look next for companion field-definition headers and call sites that write `mmDCP*`, `mmCRTC*`, and `mmAZF*` registers.

### Chunk 3: `chunk-98392a54e6dc-00003-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

This chunk is a generated register-offset catalog for DCE 12.0 display hardware. It does not implement logic; it binds symbolic MMIO register names to numeric offsets plus a `*_BASE_IDX` selector. The chunk starts mid-entry, then covers display pipe instances centered on `2`, `3`, `4`, and the beginning of `5`.

- Purpose: provide compile-time constants for display engine programming, so driver code can address the right register for each hardware block and pipe instance.
- Visible structure: repeated `#define mm... 0x....` and matching `#define mm..._BASE_IDX 2`, grouped by `// addressBlock:` comments and per-block base address comments.
- Important symbol families:
  - `mmDCP2_*`, `mmDCP3_*`, `mmDCP4_*`, `mmDCP5_*`: display controller pipe registers for graphics surfaces, flip/update control, gamma/degamma/regamma, LUT access, CSC/gamut remap, cursor, CRC, DVMM/PTE, XDMA underflow detection, stereo, and surface counters.
  - `mmLB{2,3,4}_*`: line-buffer registers for format, buffer urgency/status, vline/vblank tracking, keyer, MVP/AFR controls.
  - `mmDCFE{2,3,4}_*`: front-end clock/reset/memory power/flush controls.
  - `mmDC_PERFMON{5,6,7}_*`: performance monitor counter/control registers.
  - `mmDMIF_PG{2,3,4}_*`: pipe arbitration, watermark, urgency, stutter, low-power, repeater, DVMM status.
  - `mmSCL{2,3,4}_*`: scaler coefficient RAM, tap/filter, viewport, overscan, update, mode-change detection.
  - `mmBLND{2,3,4}_*`: blender control/update/underflow/update-lock.
  - `mmCRTC{2,3,4}_*`: timing generation, sync, blanking, interlace, counters, snapshot, interrupts, CRC windows, stereo, DRR/GSL/static-screen control.
  - `mmFMT{2,3,4}_*`: formatter clamp, dither, bit depth, CRC, stereo, 4:2:0 timing.
- Configuration pattern: instance replication is encoded in names rather than macros over an index. Base comments show the per-pipe address stride progression: blocks for pipe 2 are rooted at `0x1000`, pipe 3 at `0x1800`, pipe 4 at `0x2000`, pipe 5 at `0x2800`. Perfmon blocks use distinct higher bases (`0x2938`, `0x3138`, `0x3938` in this chunk).
- Dependencies: this header depends only on the C preprocessor, but operationally it is meant to be paired with driver MMIO access code and, typically, matching field-mask/shift definitions from related ASIC headers.
- Integration role: it is ABI-like within the driver source tree. Any code programming scanout, scaling, cursor, color pipeline, interrupts, power gating, or timing for these DCE instances will use these constants as the authoritative register map.
- Risks:
  - Wrong offset or wrong pipe instance macro would program the wrong hardware block silently.
  - Repetition across `2/3/4/5` increases copy/paste or generation-drift risk.
  - `*_BASE_IDX` is uniformly `2` in this chunk; callers must understand what that index means in the surrounding register access framework.
  - The chunk begins mid-definition and ends mid-definition, so local review should not assume completeness.
- Study notes:
  - Read by block, not linearly: `DCP -> LB -> DCFE -> PERFMON -> DMIF_PG -> SCL -> BLND -> CRTC -> FMT`, then repeated for the next pipe.
  - `DCP*` is the densest block and contains most color, surface, cursor, and flip-related registers.
  - `CRTC*` holds timing/interrupt/debug state and is the clearest place to map display timing behavior.
  - `SCL*`, `FMT*`, and `BLND*` separate scaling, output formatting, and composition responsibilities cleanly.

### Chunk 4: `chunk-98392a54e6dc-00004-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

This chunk is a register-offset catalogue for AMD DCE 12.0 display hardware. It contains only preprocessor constants: `mm*` macros naming MMIO registers and companion `*_BASE_IDX` macros, plus `// addressBlock:` and `// base address:` comments that group registers by hardware block. The content is ABI/tooling-relevant because these numeric offsets are the contract between the driver and the display engine MMIO layout.

Important visible symbol families:
- Pipe/display block 5 registers: `mmDCP5_*`, `mmLB5_*`, `mmDCFE5_*`, `mmDMIF_PG5_*`, `mmSCL5_*`, `mmBLND5_*`, `mmCRTC5_*`, `mmFMT5_*`. These cover front-end fetch/unpack, line buffer, scaler, blender, timing controller, formatter, and related memory/power/perf controls for one display pipeline.
- Video/underlay style blocks for instances 0 and 1: `mmUNP0_*` / `mmUNP1_*`, `mmLBV0_*` / `mmLBV1_*`, `mmSCLV0_*` / `mmSCLV1_*`, `mmCOL_MAN0_*` / `mmCOL_MAN1_*`, `mmDCFEV0_*` / `mmDCFEV1_*`, `mmDMIFV_PG0_*` / `mmDMIFV_PG1_*`, `mmBLNDV0_*` / `mmBLNDV1_*`, `mmCRTCV0_*` / `mmCRTCV1_*`. These expose luma/chroma surface addresses, scaling, CSC/gamma/gamut-remap state, memory power control, and video timing.
- Hotplug detect and link I/O blocks: `mmHPD0_*` through `mmHPD5_*`, `mmDP_AUX0_*` through `mmDP_AUX5_*`, `mmDIG0_*`, and the start of `mmDP0_*`. These define hotplug interrupt/control, DisplayPort AUX channel control/status, HDMI/audio/infoframe/TMDS/DIG frontend/backend, and DP main-link stream configuration.
- Performance monitor blocks: `mmDC_PERFMON8_*`, `mmDC_PERFMON11_*`, `mmDC_PERFMON12_*`, `mmDC_PERFMON2_*`, exposing counter control/state/value registers.

Configuration structure visible in the file:
- Each hardware block is annotated with a textual block name and a base address, but the macros themselves store the final register offset values such as `0x10d3` for `mmCRTC5_CRTC_H_TOTAL`.
- Nearly every register has `*_BASE_IDX 2`. In this file that looks like metadata for the register accessor layer rather than another offset.
- The numbering pattern is highly regular across instances. For example, `UNP0` and `UNP1`, or `CRTCV0` and `CRTCV1`, repeat the same logical register set at different offsets. That regularity is useful when studying instance replication.

Dependencies and integration role:
- This header depends only on the C preprocessor, but semantically it depends on companion code that performs MMIO register reads/writes using these numeric offsets.
- It is designed to be paired with per-register field-definition headers elsewhere in the ASIC register tree; this file alone provides addresses, not bitfield meanings.
- The visible comments and repeated naming scheme suggest it is generated from a hardware register database and then consumed by DRM/AMDGPU display code to program per-pipe timing, scaling, color, AUX, HPD, HDMI, and DP behavior.

Risks and maintenance concerns:
- No type safety: every register is a raw integer macro, so mixing blocks or instances is easy and would compile cleanly.
- Copy/pattern errors are hard to spot manually because many blocks differ only by instance number and offset stride.
- `*_BASE_IDX` is opaque in this chunk; misuse by accessor code would be subtle because the value is repeated uniformly.
- This is only a partial view of the file, so some register families are incomplete here, notably `mmDP0_*` which is truncated mid-block.

Study notes:
- Read the file by block, not linearly. The useful units are `DCP/LB/DCFE/DMIF/SCL/BLND/CRTC/FMT`, `UNP/LBV/SCLV/COL_MAN/DCFEV/DMIFV/BLNDV/CRTCV`, then `HPD`, `DP_AUX`, `DIG`, `DP`.
- For display-pipe bring-up, the most central groups in this chunk are `CRTC5_*`, `SCL5_*`, `FMT5_*`, `UNP*_*`, and `COL_MAN*_*`.
- For connector/link handling, focus on `HPD*`, `DP_AUX*`, `DIG0_*`, and `DP0_*`.
- Since this file has no behavioral code, useful next-step research would be locating where a few representative macros from each family are read/written in driver source.

### Chunk 5: `chunk-98392a54e6dc-00005-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

This chunk is a generated-style register-offset table for AMD DCE 12.0 display hardware. It defines `#define` macros mapping symbolic register names to MMIO offsets, plus companion `*_BASE_IDX` macros, for repeated display pipeline blocks: DisplayPort (`DP0` through `DP6`), digital encoders (`DIG1` through `DIG6`), and PHY-related blocks (`DCIO_UNIPHY*`, `DC_COMBOPHY*`).

Important symbol families visible here:
- `mmDP{N}_*`: DisplayPort link/pipeline registers for each instance, including link control (`DP_LINK_CNTL`), stream/timing (`DP_VID_*`, `DP_MSA_*`), PHY training/test (`DP_DPHY_*`, `DP_HBR2_*`), CRC/status, secondary packet/audio framing (`DP_SEC_*`), and multi-stream transport scheduling (`DP_MSE_*`).
- `mmDIG{N}_*`: digital output/encoder registers per instance, covering front/back end control (`DIG_FE_CNTL`, `DIG_BE_CNTL`), HDMI packetization (`HDMI_*`), audio formatter state (`AFMT_*`), TMDS controls (`TMDS_*`), CRC/test-pattern support, and lane enable/version.
- `mmDCIO_UNIPHY{0,1}_UNIPHY_MACRO_CNTL_RESERVED*`: large reserved register ranges exposed as named offsets, likely kept for address completeness rather than active programming.
- `mmDC_COMBOPHYCMREGS0_*`, `mmDC_COMBOPHYTXREGS0_*`, `mmDC_COMBOPHYPLLREGS0_*`: combo-PHY common, per-lane TX, and PLL control registers, including fuse, power/reset, deemphasis, per-lane TX command buses, and PLL frequency/bandwidth/calibration knobs.

Configuration/layout notes visible in the chunk:
- `// addressBlock:` comments partition the file into hardware sub-blocks and show a per-block `base address`; the offsets themselves are already absolute within this ASIC register map.
- Instance blocks are highly regular: `DP1` is essentially `DP0 + 0x100`, `DIG2` is `DIG1 + 0x100`, etc. That regularity suggests machine generation and makes cross-instance reasoning straightforward.
- Every macro in this excerpt uses `*_BASE_IDX 2`, so consumer code likely indexes these registers through a shared register-base table entry rather than per-block custom indices in this generation.

Dependencies and integration role:
- This header is data-only; it depends on downstream register access helpers and on companion mask/shift headers to make the offsets meaningful.
- Driver code that programs link training, HDMI/TMDS output, AFMT audio, CRC/test paths, or PHY bring-up will use these constants as the address source for MMIO reads/writes.
- The PHY sections sit below the logical DP/DIG blocks, so they likely support lower-level bring-up, signal integrity tuning, and board/ASIC-specific calibration.

Risks and caveats:
- This is not self-describing behaviorally; names encode intent, but field semantics live elsewhere. Using an offset without the matching bitfield definitions would be error-prone.
- The `UNIPHY` reserved names and the `COMBOPHY*` names overlap numerically in this chunk (`0x213e` onward), indicating multiple symbolic views over the same address space. Consumers must use the correct block interpretation.
- Because of the repeated structure, copy/paste or generation drift would be hard to spot manually; wrong-instance access would still look syntactically plausible.
- Reserved registers are exposed but should not be assumed safe to touch.

Study notes:
- Read this file as an address dictionary, not logic.
- Group the DP registers by task: link/stream setup, PHY training, secondary packets/audio, and MSE/MST support.
- Group DIG registers by output mode: HDMI/AFMT/TMDS versus generic CRC/test controls.
- For reverse-mapping runtime behavior, the most useful anchors in this chunk are `DP_LINK_CNTL`, `DP_DPHY_TRAINING_PATTERN_SEL`, `DP_SEC_*`, `HDMI_*`, `AFMT_*`, `TMDS_*`, and the combo-PHY PLL/TX controls.

### Chunk 6: `chunk-98392a54e6dc-00006-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

This chunk is a generated register-offset header for AMD DCE 12.0 display PHY blocks. It contains only `#define` macros: numeric MMIO register offsets plus matching `*_BASE_IDX` values, used by low-level DRM/AMD display code to address COMBOPHY and UNIPHY hardware registers without hardcoding literals in driver logic.

Important visible symbol families:
- `mmDCIO_UNIPHY{1..6}_UNIPHY_MACRO_CNTL_RESERVED*`: dense offset tables for each UNIPHY instance. In this chunk they are mostly `RESERVED*` names, which suggests the header preserves the full hardware aperture even when public semantic names are unavailable.
- `mmDC_COMBOPHYCMREGS{1..5}_COMMON_*`: common PHY control/fuse/power/reset registers such as `COMMON_FUSE1..3`, `COMMON_LANE_PWRMGMT`, `COMMON_TXCNTRL`, `COMMON_LANE_RESETS`, `COMMON_ZCALCODE_CTRL`.
- `mmDC_COMBOPHYTXREGS{1..5}_*`: per-lane TX control space, repeated for `LANE0..LANE3`, with meaningful names like `CMD_BUS_TX_CONTROL`, `MARGIN_DEEMPH`, `CMD_BUS_GLOBAL_FOR_TX`, followed by many `TX_DISP_RFU*` placeholders.
- `mmDC_COMBOPHYPLLREGS{1..5}_*`: PLL programming/observation registers such as `FREQ_CTRL0..3`, `BW_CTRL_COARSE/FINE`, `CAL_CTRL`, `LOOP_CTRL`, `VREG_CFG`, `OBSERVE0/1`, `DFT_OUT`.
- Every visible macro has `*_BASE_IDX 2`, implying callers combine these offsets with a shared register base table indexed at slot 2 rather than with per-macro base selection.

Dependencies and integration role:
- This header depends only on the C preprocessor; there is no executable logic here.
- Its consumers are driver source files that perform MMIO register reads/writes for display PHY bring-up, lane power management, TX tuning, PLL configuration, calibration, and debug/DFT paths.
- The `addressBlock` comments and `base address` annotations show the hardware block layout. Visible instances step by fixed apertures (`0x320`, `0x640`, `0x960`, `0xc80`, `0xfa0`, `0x12c0`), so higher-level code likely selects the correct PHY instance by choosing the matching macro family.

Risks visible in this chunk:
- Many offsets are duplicated across namespaces. For example, a `mmDCIO_UNIPHYn_UNIPHY_MACRO_CNTL_RESERVED*` macro and a `mmDC_COMBOPHYCMREGSn_COMMON_*` macro can map to the same numeric address. That is useful for different views of the same block, but easy to misuse if a caller picks the wrong symbolic family.
- Large volumes of `RESERVED`/`RFU` names mean limited semantic guidance. Writing these registers without a matching bitfield/spec header is high risk.
- This file is ABI-like for the driver: changing offsets, names, or instance numbering would silently break hardware programming.
- The chunk is partial. `UNIPHY6` is truncated mid-table, so conclusions should be limited to the repeating pattern, not full block completeness.

Study notes:
- Treat this file as an address map, not behavior. Real meaning comes from paired mask/shift headers and the driver code that reads/writes these offsets.
- The useful structure here is the repetition: for each PHY instance, the block decomposes into common registers, four TX lane sub-blocks, and a PLL sub-block.
- When reading call sites, first identify the PHY instance number, then the sub-block family (`CMREGS`, `TXREGS`, `PLLREGS`), then the lane-specific register if applicable.
- The overlap between `UNIPHY_MACRO_CNTL_RESERVED*` and `COMBOPHY*` symbols is a strong hint that autogenerated headers expose both coarse full-aperture numbering and more meaningful sub-block aliases over the same MMIO region.

### Chunk 7: `chunk-98392a54e6dc-00007-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

Partial chunk of an autogenerated register-offset header for AMD DCE 12.0 display/audio hardware. It defines numeric MMIO/indirect register addresses as preprocessor macros; there is no executable logic here, only the hardware programming contract the driver must match exactly.

**Purpose**
- Maps register names to offsets for several DCE display PHY, DSI, DP receiver, perfmon, calibration, VGA legacy, and Azalia/HDA audio blocks.
- Each register is paired with a `*_BASE_IDX` macro, which appears to identify the register aperture/index space used by callers.

**Important visible symbol groups**
- `mmDCIO_UNIPHY6_UNIPHY_MACRO_CNTL_RESERVED41..159` and `mmDCIO_UNIPHY8_UNIPHY_MACRO_CNTL_RESERVED0..159`
  - Large reserved/RFU regions for UNIPHY instances 6 and 8.
  - These expose address coverage even where semantics are intentionally unnamed.
- `mmDC_COMBOPHYCMREGS6_*`, `mmDC_COMBOPHYTXREGS6_*`, `mmDC_COMBOPHYPLLREGS6_*`
- `mmDC_COMBOPHYCMREGS8_*`, `mmDC_COMBOPHYTXREGS8_*`, `mmDC_COMBOPHYPLLREGS8_*`
  - COMBOPHY common, TX-lane, and PLL register families for instances 6 and 8.
  - Visible TX layout is repeated per lane (`LANE0..LANE3`) with consistent per-lane subregisters like `CMD_BUS_TX_CONTROL`, `MARGIN_DEEMPH`, `CMD_BUS_GLOBAL_FOR_TX`, and `TX_DISP_RFU*`.
- `mmDSI0_*` and `mmDSI1_*`
  - Full DSI controller programming surface: control/status, video/command mode setup, DMA, readback, triggers, CRC, timing, BIST, interrupts, lane control, FIFO, TE, perf.
  - `DSI1` is a mirrored second instance with the same register naming set.
- `mmDPRX_SD0_*` and `mmDPRX_SD1_*`
  - DisplayPort receiver stream-decode/de-framing registers: MSA capture, VBID, line/timer status, SDP/audio status, measured totals, error reporting.
- `mmDC_PERFMON10_*`
  - Performance monitor counter/control registers.
- `mmCOMP_EN_CTL`, `mmCOMP_EN_DFX`, `mmZCAL_FUSES`
  - Z-calibration / comparator-related calibration/fuse block.
- Commented-out VGA definitions
  - Legacy VGA aliases are present but disabled in this chunk.
- `mmCORB_*`, `mmRIRB_*`, `mmAZSTREAM*_*`
  - Azalia/HDA controller core plus stream descriptor registers.
- `ixAZF0STREAM*_*`, `ixAZF0ENDPOINT*_*`, `ixAZF0INPUTENDPOINT*_*`
  - Indirect-indexed audio stream/endpoint/input-endpoint registers, covering FIFO/latency counters and codec widget/pin control surfaces.

**Dependencies and integration role**
- This header depends only on the C preprocessor.
- It is meant to be consumed by code that performs raw register access; by itself it does not describe bitfields or access sequences.
- Address-block comments (`// addressBlock: ...`, `// base address: ...`) are important context for matching offsets to hardware instances and for generator/tool validation.

**Notable patterns**
- `mm...` macros denote direct register offsets; `ix...` macros denote indexed/indirect register spaces.
- Most display-path registers in this chunk use `BASE_IDX 2`; Azalia core/stream registers use `BASE_IDX 0`; some aliases use `BASE_IDX 1`.
- Many blocks are strict replicas with instance renaming:
  - `DSI0` vs `DSI1`
  - `DPRX_SD0` vs `DPRX_SD1`
  - `AZSTREAM0..7`
  - `AZF0ENDPOINT0..7`
  - `AZF0INPUTENDPOINT0..3`
- Some numeric offsets are intentionally aliased under different names at the same location, for example:
  - `mmCORB_WRITE_POINTER` and `mmCORB_READ_POINTER`
  - `mmCORB_CONTROL`, `mmCORB_STATUS`, `mmCORB_SIZE`
  - `mmAZSTREAM*_..._FIFO_SIZE` and `..._FORMAT`

**Risks**
- Aliased offsets make incorrect field interpretation easy if call sites use the wrong symbolic name.
- Reserved/RFU-heavy regions should not be treated as writable/documented functionality just because offsets exist.
- Because the file is pure offset data, any generator error or manual edit would silently misprogram hardware; there is no type safety or runtime validation here.
- Mirrored instance blocks invite off-by-instance mistakes when selecting DSI/DPRX/Azalia stream or endpoint numbers.

**Study notes**
- Read this as a hardware map, not as driver logic.
- Start from the address-block boundaries; they partition the header into meaningful subsystems.
- For reverse lookup, the naming scheme is highly regular: `<instance>_<subblock>_<register>`.
- The repeated lane/stream/endpoint layouts suggest the file was machine-generated from a register database, which is useful when checking consistency across instances.

### Chunk 8: `chunk-98392a54e6dc-00008-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

This chunk is the tail of a generated register-offset header for DCE 12.0. It contains only `#define` constants, so its purpose is to give low-level AMD display/audio driver code symbolic names for indirect register indices rather than embedding raw hex values.

Important symbols/configuration visible here:
- `ixAZF0INPUTENDPOINT4_...` through `ixAZF0INPUTENDPOINT7_...`: repeated Azalia input-endpoint register maps for endpoints 4-7. Each block exposes the same converter/pin controls such as format, stream ID, digital converter, capabilities, hot-plug, multichannel enable, HBR, LPIB snapshot/timer, and infoframe.
- `ixAZALIA_F2_...`: a larger F2 codec index space covering codec root/function metadata, converter controls, pin controls, input-converter/input-pin controls, power/reset, channel allocation, audio descriptors, sink info access, multichannel enables, HBR, LPIB, channel status, and configuration defaults.
- `ixAUDIO_DESCRIPTOR*` and `ixSINK_DESCRIPTION*`: table-style descriptor slots, indicating indexed access to EDID-like or HDMI/DP audio sink metadata.
- `ixAZALIA_INPUT_CRC*_*` and `ixAZALIA_CRC*_*`: per-channel CRC result indices, likely for validation/debug of audio paths.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: legacy VGA sequencer/CRTC/graphics/attribute controller index constants.

Dependencies and integration role:
- This file has no runtime logic; it is a preprocessor interface consumed by register-access code elsewhere.
- The `// addressBlock: ...` comments matter: many offsets repeat numerically across different blocks, so callers must already know which indirect address space/base selector they are programming.
- Integration-wise, this header is part of the hardware-definition layer: it translates ASIC database output into C symbols used by DRM/AMDGPU audio, sink-query, debug, and legacy VGA support code.

Risks:
- Numeric reuse across blocks is easy to misuse. For example, many endpoint registers start at the same small offsets, so using the wrong macro family can silently target the wrong block.
- Some names are aliases for the same offset, e.g. `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `_DATA` both map to `0x3776`; consumers must understand whether that register is command/data multiplexed.
- Because this is generated constant data, correctness depends on exact naming and value fidelity; a single bad define would propagate into hardware programming bugs that compile cleanly.

Study notes:
- The repeated endpoint4-7 blocks suggest a templated hardware layout for multiple HDMI/DP audio input endpoints.
- The F2 codec section is the densest and most semantically important part of this chunk; it looks like the central map for Azalia codec control/query operations.
- The file ends with legacy VGA index tables and the closing `#endif`, confirming this is the final chunk of the header.
