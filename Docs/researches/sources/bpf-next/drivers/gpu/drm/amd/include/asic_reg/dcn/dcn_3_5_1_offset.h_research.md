# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h/chunk-5cf818fb5e3e-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h/chunk-5cf818fb5e3e-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h/chunk-5cf818fb5e3e-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h/chunk-5cf818fb5e3e-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h/chunk-5cf818fb5e3e-00005-of-00006_research.md` |
| 6 | 1310720-1544947 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h/chunk-5cf818fb5e3e-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5cf818fb5e3e-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

**Purpose:** Hardware register-offset header for AMD DCN 3.5.1 display/audio blocks. It defines preprocessor constants mapping register or indexed-register names to MMIO/register offsets plus `_BASE_IDX` selector values used by AMDGPU display driver register access macros.

**Important symbols/configuration:**
- Header guard: `_dcn_3_5_1_OFFSET_HEADER`.
- `reg*` symbols describe direct register offsets, usually paired with `reg*_BASE_IDX`.
- `ix*` symbols describe indexed register addresses for Azalia/HDA codec, endpoint, stream, CRC, descriptor, and sink-info spaces.
- Visible blocks include:
  - HDA/Azalia controller registers: `regGLOBAL_CAPABILITIES`, `regCORB_*`, `regRIRB_*`, `regAZALIA_*`.
  - Audio streams/endpoints: `AZF0STREAM0..15`, `AZF0ENDPOINT0..7`, `AZF0INPUTENDPOINT0..7`.
  - DCCG clock/display timing registers: pixel-rate controls, DTO phase/modulo, DSC/DPP clocks, audio DTOs, vsync counters.
  - DMU/DMCUB registers: power-gating domains, interrupt routing, mailbox/inbox/outbox, scratch registers, memory regions, fault addresses.
  - MMHUBBUB/MCIF writeback and hubbub VM/security/warmup registers.
  - DCHUBBUB SDPIF and return-path registers near the end of the visible chunk.

**Dependencies:** This file has no C includes and no executable logic. Its consumers must provide register access infrastructure that interprets offsets and base indices. The symbol naming convention implies integration with AMD display register-list macros that concatenate `reg` and `_BASE_IDX` definitions.

**Integration role:** Acts as an ASIC-specific ABI map between driver code and DCN 3.5.1 hardware. Higher-level DC/DMU/DMCUB/HDA code can use stable symbolic names instead of literal offsets, while selecting the correct register aperture through `_BASE_IDX`.

**Risks:**
- Offset correctness is critical; a wrong constant can direct writes to unrelated hardware registers.
- Many aliases intentionally share offsets, such as version fields or index/data-style registers. Consumers must know bitfields from companion mask/shift headers, not this file alone.
- The chunk ends mid-definition at `regDCHUBBUB_DET3_CTRL`, so the source file is incomplete here and later register blocks or the closing guard are unavailable.
- Repeated endpoint/stream blocks are easy to misuse by copy/paste because names differ mainly by numeric instance.

**Study notes:**
- Treat this as generated hardware description data, not hand-written control flow.
- Distinguish direct `reg*` offsets from indexed `ix*` addresses.
- Pair every direct register with its `_BASE_IDX` when studying call sites.
- For behavior, look for consumers of these symbols and companion mask/shift headers; this file only names addresses, not field semantics.

### Chunk 2: `chunk-5cf818fb5e3e-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

Partial chunk of an AMD DCN 3.5.1 ASIC register-offset header. It defines preprocessor constants mapping symbolic display-engine register names to MMIO-style offsets, plus matching `*_BASE_IDX` constants. All visible `*_BASE_IDX` values are `2`.

Purpose: provide compile-time register address symbols for AMDGPU display code. The visible region covers DCHUBBUB arbitration, VM context registers, HUBP/HUBPREQ/HUBPRET/cursor blocks for pipes 0-3, DPP/CNVC/DSCL/CM blocks for DPP 0-2, and DC perfmon blocks.

Important symbol groups:
- `regDCHUBBUB_ARB_*`: arbitration, QoS, DRAM state, watermark sets A-D, p-state change watermarks, MALL, timeout, global timer, surface checks, VTG controls, soft reset, clock/control/status/debug.
- `regDCN_VM_CONTEXT0_*` through `regDCN_VM_CONTEXT15_*`: VM context controls and page-table base/start/end address registers, followed by default address and VM fault registers.
- `regHUBP{0..3}_*`: surface config, viewport, request sizing, clock, MALL, debug, measurement, status.
- `regHUBPREQ{0..3}_*`: surface pitch/address/meta-address, flip/in-use tracking, TTU/QoS timing, VM aperture/TLB, blanking/destination/prefetch/vblank/flip/nominal delivery parameters, cursor settings, memory power and status registers.
- `regHUBPRET{0..3}_*`: return/read-line control, interrupt, value, and status registers.
- `regCURSOR0_{0..3}_*`: cursor control, surface address, size, position, hotspot, stereo, memory power, DMDATA control/status/software data.
- `regDPP_TOP{0..2}_*`, `regCNVC_CFG{0..2}_*`, `regCNVC_CUR{0..1}_*`, `regDSCL{0..1}_*`, `regCM{0..1}_*`: display pipe processing, color conversion, cursor conversion, scaler, and color-management registers.
- `regDC_PERFMON6` through `regDC_PERFMON12`: perf counter/perfmon control, state, current value, high/low counter registers.

Dependencies are purely preprocessor-level: this file supplies macros and does not include code, types, functions, or runtime logic in the visible chunk. Consumers must pair these offset macros with matching mask/shift headers and register access helpers elsewhere.

Integration role: this is ABI/binary-tooling-relevant hardware description data. The numeric constants are the contract between driver code and the DCN 3.5.1 hardware register map. The repeated pipe-indexed naming pattern lets shared display code select per-instance registers by macro naming or generated register tables.

Risks:
- Any wrong offset silently targets the wrong hardware register.
- The chunk starts mid-definition, so file-level guards/includes and earlier register ranges are not visible.
- Repeated blocks are highly regular but not identical in absolute offsets; copy/paste or generator errors would be hard to spot manually.
- The `BASE_IDX` value is uniform here, but consumers may rely on that bank index when calculating register addresses.

Study notes:
- Treat this header as generated or table-like source, not hand-written logic.
- Compare pipe instances by block: HUBP0 starts at `0x05e5`, HUBP1 at `0x06c1`, HUBP2 at `0x079d`, HUBP3 at `0x0879`; each instance repeats the same register families.
- DPP blocks similarly repeat with shifted offsets: DPP0 begins around `0x0cc5`, DPP1 around `0x0e30`, DPP2 around `0x0f9b`.
- When debugging register access, verify both the symbolic macro and its paired `*_BASE_IDX`.

### Chunk 3: `chunk-5cf818fb5e3e-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

Partial view of an AMDGPU DCN 3.5.1 ASIC register-offset header. This chunk is almost entirely `#define` constants mapping symbolic register names to hex offsets, plus paired `_BASE_IDX` constants, all visible `_BASE_IDX` values being `2`.

Purpose: provide compile-time register identifiers for display hardware blocks in AMD DCN 3.5.1. Driver code can refer to stable symbolic names such as `regOTG0_OTG_CONTROL` or `regDP_AUX0_AUX_CONTROL` instead of hard-coded numeric MMIO offsets.

Important visible register groups:

- DPP2/DPP3 display pipe blocks:
  - `CNVC_CFG2/3_*`: pixel format conversion, color keying, alpha LUT, pre-CSC matrices, degamma/realpha/dealpha.
  - `CNVC_CUR2/3_*`: cursor control and cursor color/scale-bias registers.
  - `DSCL2/3_*`: scaler coefficients, filter ratios/init values, recout/MPC size, line buffer, memory power, output buffer.
  - `CM2/3_*`: color management, post-CSC, gamut remap, bias, gamma correction LUT/RAM A/B regions, HDR multiplier, memory power, debug index/data.
  - `DPP_TOP3_*`: DPP control, soft reset, CRC, host read control.
- OPP/output pipeline blocks for instances 0-3:
  - `FMT0..3_*`: clamp, dynamic expansion, bit depth, dither seeds, 4:2:0/4:2:2 controls.
  - `DPG0..3_*`: display pattern generator controls, dimensions, colors, status.
  - `OPPBUF0..3_*`, `OPP_PIPE0..3_*`, `OPP_PIPE_CRC0..3_*`: output buffer, pipe control, CRC masks/results.
  - `DSCRM0..3_DSCRM_DSC_FORWARD_CONFIG`: DSC remap/forward configuration.
- OPTC/ODM/OTG blocks:
  - `ODM0..3_OPTC_*`: input global/data format/width/clock/memory configuration.
  - `OTG0..3_*`: timing generator totals, blank/sync timing, interrupts, frame/status counters, CRC windows/data, global sync, DRR, DSC start, update status.
  - `OPTC_MISC_*`: GSL source, DLPC/clock, ODM memory power/status, spare register.
- DIO/link-side blocks:
  - `DC_I2C_*`: I2C/DDC control, arbitration, speed/setup per DDC channel, transactions, EDID detection.
  - `DIO_*`: DCN status, scratch registers, link controls A-F, memory/clock/power, PSP interrupt status/clear.
  - `HPD0..4_*`: hotplug-detect interrupt/control/filter registers.
  - `DP_AUX0..4_*`: DisplayPort AUX control/status/data, DPHY TX/RX control/status, GTC sync, PHY wake control.
- Perf monitors:
  - `DC_PERFMON13`, `14`, `16`, `17`, `18` expose common counter control/state/value high/low registers for different display sub-blocks.

Dependencies are purely preprocessor-level: this header likely depends on consumers including it alongside matching mask/shift headers and register-access macros. No functions, structs, enums, includes, or executable logic are visible in this chunk.

Integration role: this file is ABI/binary-tooling-relevant because the numeric offsets are hardware contract data. Register-access tables and macros in the AMD display driver will compose these `reg*` constants with field masks/shifts to program display planes, color pipelines, timing generators, AUX/I2C, HPD, CRC, and perf counters.

Risks:

- Offsets must exactly match DCN 3.5.1 hardware; a wrong value can program the wrong MMIO register.
- The chunk begins mid-definition (`0x0fb0` before `regCNVC_CFG2_COLOR_KEYER_GREEN_BASE_IDX`), so full context and header guards are not visible.
- Many register families are repeated per instance with regular spacing, but consumers should not derive missing offsets unless the full generated header confirms them.
- Some names preserve apparent hardware spelling, e.g. `DRR_CONTOL2`; correcting such spelling would likely break existing generated-name consumers.

Study notes: read this as generated register map data, not handwritten driver logic. The meaningful structure is in the addressBlock comments and symbol prefixes: `DPP`, `CNVC`, `DSCL`, `CM`, `OPP`, `ODM`, `OTG`, `DIO`, `HPD`, and `DP_AUX` identify the display pipeline stage being controlled.

### Chunk 4: `chunk-5cf818fb5e3e-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

This chunk is a generated-style AMD DCN 3.5.1 register offset header. It defines preprocessor constants mapping display-controller hardware register names to MMIO/register offsets, plus paired `_BASE_IDX` constants. The visible content is entirely macro data, not executable logic.

Purpose: provide symbolic register offsets for AMDGPU display code, especially DC/DIO/DCIO blocks used by DisplayPort, HDMI/TMDS, AUX, VPG, AFMT audio formatting, DME, GPIO/DDC/HPD, UNIPHY, and panel power sequencing.

Important symbols and structure:
- `regDP_AUX4_*`: tail of AUX4 DisplayPort AUX PHY/control/status register definitions.
- Repeated DIG pipelines:
  - `regVPG0_*` through `regVPG4_*`: video packet generator registers, including generic packet access/data, GSP update controls, MPEG/ISRC info, and memory power.
  - `regAFMT0_*` through `regAFMT4_*`: audio formatter registers for ACP, VBI/audio packet control, HDMI audio info, IEC 60958 fields, CRC, ramp controls, status, interrupts, and memory power.
  - `regDME0_*` through `regDME4_*`: DME control and memory control.
  - `regDIG0_*` through `regDIG4_*`: digital frontend/backend, HDMI packet/audio/infoframe/ACR/TMDS controls, CRC/test pattern/FIFO/version registers.
  - `regDP0_*` through `regDP4_*`: DisplayPort link, MSA, DPHY, secondary-data/audio, MST/MSE, DSC, ALPM, GSP, symbol counters, and metadata transmission registers.
- DCIO/global display I/O:
  - `regDC_GENERICA`, `regDC_GENERICB`, `regDCIO_CLOCK_CNTL`, `regDC_REF_CLK_CNTL`, UNIPHY link/channel crossbar controls, soft reset, pattern generator, pinstraps, swaplock/genlock pad controls.
- GPIO/DDC/HPD:
  - `regDC_GPIO_DDC1_*` through `DDC5_*`, `DDCVGA_*`, `HPD_*`, `GENLK_*`, drive strength, AUX control, pullup/RX enable, and power-sequencing GPIO registers.
- UNIPHY reserved blocks:
  - `regDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0..57`
  - `regDCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0..57`
  - `regDCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED0..57`
  - `regDCIO_UNIPHY4_UNIPHY_MACRO_CNTL_RESERVED0..57`
- Panel power sequencing begins at the end:
  - `regPWRSEQ0_DC_GPIO_PWRSEQ_EN`
  - `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL`
  - `regPWRSEQ0_DC_GPIO_PWRSEQ_MASK`
  - `regPWRSEQ0_DC_GPIO_PWRSEQ_A_Y`
  - `regPWRSEQ0_PANEL_PWRSEQ_CNTL`
  - chunk cuts off at `regPWRSEQ0_PANEL_PWRSEQ_STATE`.

Configuration pattern:
- Every visible register macro has a matching `_BASE_IDX` macro, and all visible `_BASE_IDX` values are `2`.
- Address blocks are annotated in comments with hardware block names and base addresses, for example `dce_dc_dio_dig0_*`, `dce_dc_dcio_dcio_chip_dispdec`, and `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`.
- DIG/DP instances are regular and offset-shifted: visible instances `0..4` repeat the same register families with different numeric offsets and address block base comments.

Dependencies:
- This header depends on consumers knowing the AMDGPU register access convention: these `reg*` offsets and base-index values are normally consumed by register tables/macros elsewhere in the AMD display driver.
- It does not include type definitions, bit masks, shifts, or accessor functions in this chunk; those must come from other headers/source files not shown.

Integration role:
- Acts as ABI/binary-tooling-relevant hardware metadata: wrong values would make the driver read/write incorrect MMIO registers.
- Likely included by DCN 3.5.1 display resource or hardware-sequencing code to populate register address tables for per-link/per-DIG/per-DP operations.
- The repeated DIG/DP/VPG/AFMT/DME families support multi-output display pipelines.

Risks:
- Manual edits are high risk because offsets are dense, repetitive, and hardware-specific.
- Copy/paste mistakes between DIG/DP instances could silently target the wrong display engine.
- The `_BASE_IDX` value is uniform here; changing one inconsistently could break register access calculation.
- Some address blocks have gaps and reserved ranges; code must not assume contiguous semantic registers from contiguous macro values.
- The chunk is partial at both boundaries, so complete coverage of AUX4 and PWRSEQ0 cannot be assessed from this view.

Study notes:
- Treat this file as generated register-map data, not hand-authored logic.
- When studying consumers, search for exact macro names like `regDP0_DP_LINK_CNTL`, `regDIG0_HDMI_CONTROL`, or `regDC_GPIO_HPD_A`.
- Compare instance families by suffix rather than numeric value: `regDPn_DP_*`, `regDIGn_*`, `regAFMTn_*`, and `regVPGn_*` are the useful conceptual groupings.
- For bit meanings, this offset header is insufficient; pair it with the corresponding mask/shift headers for DCN 3.5.1.

### Chunk 5: `chunk-5cf818fb5e3e-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

This chunk is a generated-style AMD DCN 3.5.1 register offset header. It defines preprocessor constants mapping named display-engine registers to numeric offsets, plus matching `_BASE_IDX` constants that identify the register base/aperture group. There are no functions, structs, control flow, or runtime logic visible here.

Important visible register groups include:

- `PWRSEQ0/1`: panel power sequencing, GPIO power sequence control, backlight PWM control, delay/reference divider registers.
- `DSC_TOP`, `DSCCIF`, `DSCC` instances `0..3`: Display Stream Compression control, PPS configuration registers `DSCC*_DSCC_PPS_CONFIG0..22`, status, interrupt, memory power, error/statistics, and rate-buffer fullness registers.
- `DC_PERFMON19..22` and `DC_PERFMON3`: display performance counter/control/status registers tied to DSC and writeback blocks.
- `DWB`: display writeback top-level control, flow/window/source sizing, CRC, overflow, reset, host read, memory power, and output control.
- `DWB` color pipeline: HDR multiplier, gamut remap matrices, output gamma LUT/index/data/control, RAM A/B region/start/end/offset registers.
- `DCHVM`: display HVM/RIOMMU-related control, clock, memory, and status registers.
- HPO DisplayPort blocks:
  - `DP_STREAM_ENC0..3`
  - `APG0..3`
  - `DME6..9`
  - `VPG6..9`
  - `DP_SYM32_ENC0..3`
  - `DP_LINK_ENC0..1`
  - `DP_DPHY_SYM320..321`
- `MPC/MPCC`: multi-plane composition blocks, including `MPCC0..3`, per-MPCC top/bottom selection, OPP routing, gains, background color, memory power, status.
- `MPCC_OGAM0..3`: per-MPCC output gamma and gamut remap register sets.
- `MPC` config begins near the end with clock/reset/CRC/perfmon/bypass background registers; the chunk ends mid-definition at `regMPC_BYPASS_BG_GB`.

Dependencies are implicit C preprocessor consumers: AMDGPU/DC display code can include this header and use these names in register tables or register access macros. The visible `_BASE_IDX` values are mostly `2` for display decoder/DCN blocks and `3` for MPC/MPCC blocks, so consumers must pair offsets with the correct base index.

Integration role: this file is hardware ABI data for the AMD display driver. The symbolic names decouple driver code from raw register numbers while preserving exact ASIC-specific offsets. The repeated instance naming pattern lets common display code address multiple DSC, DP, VPG, APG, DME, MPCC, and OGAM instances by selecting the appropriate macro set.

Risks and notes:

- This appears generated; manual edits are risky because any offset or base-index error can program the wrong hardware register.
- `regAPG1_APG_PACKET_CONTROL` is defined twice with the same value `0x3707` in this chunk. It is harmless if identical, but it is still a duplicate macro definition and may produce warnings depending on compiler settings.
- The chunk starts and ends mid-file, so include guards, license text, earlier/later register definitions, and related mask/shift headers are not visible.
- The file exposes offsets only, not bit fields. Correct usage likely requires companion mask/shift headers or register accessor definitions elsewhere.
- Study pattern: each hardware block is introduced by `// addressBlock` and `// base address`, followed by `reg...` and `reg..._BASE_IDX` pairs. The numeric offsets are the key ABI surface; the comments help map logical display subblocks to hardware address blocks.

### Chunk 6: `chunk-5cf818fb5e3e-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

Partial view of a generated-style AMD DCN 3.5.1 ASIC register offset header. This chunk contains only preprocessor constants mapping symbolic register names to numeric offsets plus matching `_BASE_IDX` selector values. It ends the include guard with `#endif`.

Purpose: provide compile-time register identifiers for AMD display driver code that needs to access DCN display hardware blocks by symbolic name rather than raw offsets.

Important symbol groups visible:

- MPC/output color pipeline: `regMPC_OUT{0..3}_*`, CSC mode/coefficient registers, denorm clamp/control registers, pending/vupdate lock registers.
- Performance counters: `regDC_PERFMON15_*`, `regDC_PERFMON23_*`.
- HDMI/HPO blocks: `regAFMT5_*`, `regVPG5_*`, `regDME5_*`, `regHPO_TOP_*`, `regDP_STREAM_MAPPER_CONTROL{0..3}`, `regHDMI_*`.
- ABM/backlight blocks: repeated `regABM{0..3}_*` sets for PWM levels, ambient/user/target/current/final duty cycle, ACE/LS/HG histogram and luminance statistics, sample rates, and master lock.
- MPCC MCM color-management blocks: repeated `regMPCC_MCM{0..3}_*` sets for shaper LUTs, 3D LUT, 1D LUT, RAMA/RAMB region controls, offsets, slopes, and memory power control.
- DLPC/DPIA/DIO/HDA audio: `regDLPC_*`, `regDPIA_MU_*`, `regAZCONTROLLER1_*`, `regAZENDPOINT1_*`, `regDIO_DPIA_MUX*`, `regDIG*_STREAM_MAPPER_CONTROL`.

Configuration pattern: every register macro has a companion `*_BASE_IDX`. Most display/HPO/MPC/DPIA entries use base index `3`; some DIO/DLPC entries use `2`; HDA controller/endpoint registers mostly use `0`, with `regAZCONTROLLER1_WALL_CLOCK_COUNTER_ALIAS_BASE_IDX` using `1`.

Dependencies/integration: this header is intended to be included by AMD DRM display code or register-table macros that combine `reg...` offsets and base indices with lower-level MMIO access helpers. The visible code has no functions, types, or runtime logic; its correctness depends entirely on matching the hardware register map.

Risks:

- Register aliases are intentional-looking in HDA blocks: several `AZCONTROLLER1_*` symbols share the same offset, e.g. CORB read/write pointer at `0x0000`, CORB control/status/size at `0x0001`, and immediate command fields at `0x0006`. Callers must rely on bitfield definitions elsewhere.
- The repeated ABM and MPCC MCM register families are easy to mis-index manually; suffix number and offset progression matter.
- A wrong `_BASE_IDX` is as dangerous as a wrong offset because access helpers likely use both values to resolve the actual register address.
- This chunk starts mid-file, so earlier include guards, generation metadata, and preceding register definitions are not visible.

Study notes: read this as hardware ABI data, not algorithmic code. The useful mental model is “symbolic register map by hardware block.” When tracing driver behavior, search for these exact `reg...` names in implementation files to find where a block is programmed, then pair this offset header with the corresponding mask/shift header for field-level meaning.
