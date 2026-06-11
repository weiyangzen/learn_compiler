# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h/chunk-6b3ad190e5d7-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h/chunk-6b3ad190e5d7-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h/chunk-6b3ad190e5d7-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h/chunk-6b3ad190e5d7-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h/chunk-6b3ad190e5d7-00005-of-00006_research.md` |
| 6 | 1310720-1539708 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h/chunk-6b3ad190e5d7-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6b3ad190e5d7-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

**Purpose:** Auto-generated-style AMD DCN 3.1.5 register offset header for the DRM AMDGPU display stack. This chunk defines preprocessor constants mapping symbolic register names to MMIO register offsets and companion `*_BASE_IDX` values.

**Important symbols/configuration:** The file is guarded by `_dcn_3_1_5_OFFSET_HEADER`. Register names use `reg...` macros, for example `regDENTIST_DISPCLK_CNTL`, `regDMCUB_CNTL`, `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A`, `regHUBP0_DCSURF_SURFACE_CONFIG`, and `regHUBPREQ1_DCSURF_FLIP_CONTROL2`. Each register usually has a paired `reg..._BASE_IDX` macro. Visible base index values are mainly `2`, with some `0` and `1`, indicating different register base-address spaces used by AMD register access helpers.

**Functional areas visible:** The chunk covers display clock generation/control (`DCCG`, `DP_DTO`, `DPPCLK`, `DSCCLK`, `SYMCLK`), DMCU/DMCUB firmware and mailbox registers, display writeback (`DWB`, `MCIF_WB`), VGA compatibility registers, MMHUBBUB/DCHUBBUB memory and arbitration registers, Azalia HDMI/DP audio registers, VM context/page-table registers, HUBP/HUBPREQ/HUBPRET surface fetch registers, cursor registers, interrupt destinations, power-gating, clock-gating, CRC, performance monitor blocks, and memory power controls.

**Dependencies:** This header has no includes and defines no functions or types. Its consumers must supply the register access machinery that interprets `regX` plus `regX_BASE_IDX`. It likely pairs with separate shift/mask headers for bitfields, but those are not visible in this chunk.

**Integration role:** This is ABI/binary-tooling-relevant hardware mapping data: driver code uses these constants to read/write exact DCN 3.1.5 display hardware registers. The symbolic names decouple higher-level display logic from raw offsets while preserving hardware-specific layout.

**Risks:** Any incorrect offset or base index can cause writes to the wrong MMIO register, leading to display failures, hangs, firmware mailbox breakage, VM faults, or power-management instability. Duplicate offsets are intentional in legacy/indexed register areas, e.g. VGA aliases, so deduplication or “cleanup” would be dangerous. This chunk ends mid-definition after `regHUBPREQ1_DCSURF_FLIP_CONTROL2_BASE_IDX`, so the file is incomplete here.

**Study notes:** Read this as a register map, not algorithmic code. Focus on block comments like `addressBlock:` and `base address:` to understand hardware grouping. Repeated numbered blocks such as `HUBP0`/`HUBP1`, `DC_PERFMON0`...`DC_PERFMON7`, VM contexts `0`...`15`, Azalia streams/endpoints, and watermark sets `A`...`D` show scalable hardware instances.

### Chunk 2: `chunk-6b3ad190e5d7-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

Partial generated-style C header defining DCN 3.1.5 AMD display register offset macros. This chunk contains only preprocessor constants, no functions, types, includes, control flow, or tests.

Purpose: maps symbolic register names to numeric MMIO/register-index offsets for AMD DRM display hardware blocks. Each visible register has a paired `*_BASE_IDX` macro, consistently set to `2`, indicating the register base/index selector used by consumers.

Important symbols/configuration:
- `regHUBPREQ1_*`, `regHUBPREQ2_*`, `regHUBPREQ3_*`: HUBP request-side surface, VM, prefetch, flip, blanking, TTU/QoS, cursor, memory power, and timing parameter registers.
- `regHUBP2_*`, `regHUBP3_*`: HUBP surface config, viewport, request size, clock, VMPG, debug, and measurement-window registers.
- `regHUBPRET1_*` through `regHUBPRET3_*`: return/read-line control, interrupt, status, and memory power registers.
- `regCURSOR0_1_*` through `regCURSOR0_3_*`: cursor surface address, size, position, hot spot, stereo, DMDATA, and cursor memory power registers.
- `regDC_PERFMON8_*` through `regDC_PERFMON12_*`: display performance monitor counter/control/value registers.
- `regCNVC_CFG0/1/2_*`, `regCNVC_CUR0/1/2_*`: DPP converter pixel format, color keying, pre-CSC, degamma/alpha, cursor color/control registers.
- `regDSCL0/1/2_*`: scaler coefficient RAM, scale ratios/init, overscan, RECOUT/MPC sizes, line buffer, OBUF, and memory power registers.
- `regCM0/1/2_*`: color management CSC/gamut remap matrices, gamma correction LUTs, blend gamma LUTs, shaper LUTs, 3D LUT controls, HDR multiplier, and memory power registers.
- `regDPP_TOP0/1_*`: DPP control, soft reset, CRC, and host read control registers.

Dependencies: no source-level dependencies are visible in this chunk beyond the C preprocessor. The macros are intended for other driver code to include and use with register read/write helpers or register table initializers.

Integration role: this file is hardware-interface data, not behavior. It binds driver symbolic register access to the DCN 3.1.5 register map. The repeated instance pattern shows parallel display pipeline blocks: HUBP/HUBPREQ/HUBPRET/CURSOR instances `1-3`, DPP/CM/DSCL/CNVC instances `0-2` in this chunk.

Risks:
- Incorrect numeric offsets or `_BASE_IDX` values would direct MMIO accesses to the wrong register and can cause display corruption, hangs, bad power sequencing, or broken performance counters.
- The file is highly repetitive and likely generated; manual edits are risky because instance blocks differ mostly by prefix and offset ranges.
- This chunk starts and ends mid-file, so guard macros, includes, preceding instance definitions, and trailing `regCM2_*` definitions are not visible.
- Register names encode hardware semantics, but bit fields are not present here; safe use requires matching mask/shift definitions from other headers.

Study notes:
- Treat these as register address constants, not APIs.
- Follow the naming pattern: `reg<block><instance>_<REGISTER>` plus `reg<block><instance>_<REGISTER>_BASE_IDX`.
- Address block comments give useful grouping context, e.g. `dce_dc_dpp1_dispdec_cm_dispdec` with base address `0x5ac`, but the macro values themselves are the constants consumed by code.
- For behavior, search consumers of representative macros such as `regHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS`, `regCM1_CM_3DLUT_DATA`, or `regDSCL0_SCL_MODE`.

### Chunk 3: `chunk-6b3ad190e5d7-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

This chunk is a generated-style AMD DCN 3.1.5 register offset header. It defines C preprocessor symbols mapping named display hardware registers to numeric offsets, paired with `*_BASE_IDX` macros selecting a register base index. The visible content is data-only: no functions, structs, includes, guards, or bitfield masks appear in this slice.

Important visible register groups include:

- `regCM2_*` and `regCM3_*`: color-management pipeline registers for gamma correction, blend gamma, shaper LUTs, 3D LUTs, HDR multiplier, dealpha, coefficient format, memory power control/status, and test debug access.
- `regDPP_TOP2_*`, `regDPP_TOP3_*`: DPP control, soft reset, CRC values/control, and host read control.
- `regCNVC_CFG3_*`, `regCNVC_CUR3_*`: DPP3 conversion, pixel format, color keying, pre-CSC matrices, cursor color/control.
- `regDSCL3_*`: scaler coefficient RAM, scale ratios/init values, overscan, recout/MPC sizing, line buffer, output buffer, and scaler memory power controls.
- `regMPCC0_*` through `regMPCC3_*`: MPC compositing pipe controls, selection, gains, background color, update lock, memory power, and status.
- `regMPC_*`: MPC global clock/reset/CRC/perfmon, pending status, vupdate lock sets, DWB mux, OCSC output mux/denorm/CSC, and RMU shaper/3D LUT resources.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*`: per-MPCC output gamma LUT RAM A/B regions and gamut remap matrices.
- `regABM0_*`: adaptive backlight/PWM and luma histogram/control registers; the chunk ends mid-ABM define.

Dependencies are implicit C preprocessor consumers elsewhere in the AMDGPU display driver. The paired `regX` and `regX_BASE_IDX` convention is meant for register access helpers that need both an offset and a base-address table index. In this chunk, DPP/CNVC/DSCL/CM blocks use base index `2`, while MPC/MPCC/OGAM/OCSC/RMU/ABM blocks use base index `3`.

Integration role is hardware address binding: these constants are part of the driver’s ABI with the display engine MMIO register layout. Exact hex values are semantically important and should be treated as generated hardware data, not ordinary tunable configuration.

Risks: a wrong offset or base index can direct reads/writes to unrelated hardware registers, causing display corruption, failed modesets, bad power sequencing, or misleading diagnostics. The repetitive names make copy/paste errors hard to spot. This chunk also starts and ends mid-file, so include guards, generator metadata, and adjacent register ranges are not visible.

Study notes: the file is organized by `// addressBlock` comments with visible base-address annotations. Repeated RAM region registers follow predictable ranges such as `REGION_0_1` through `REGION_32_33`; MPCC instances show regular offset spacing, and OGAM instances repeat the same LUT/remap layout per instance. Treat this header as a register map reference: pair it with the matching mask/shift header and the call sites that populate DCN register tables to understand actual field programming.

### Chunk 4: `chunk-6b3ad190e5d7-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

This chunk is a generated-style C header containing AMD DCN 3.1.5 MMIO register offset macros. It has no executable logic, types, functions, or includes in the visible range; its purpose is to provide symbolic register addresses plus matching `_BASE_IDX` selectors for display driver code that reads/writes hardware registers.

Important visible register groups:

- `regABM1_*`, `regABM2_*`, `regABM3_*`: Adaptive Backlight Management / PWM and histogram/luma registers. These include ambient/user/target/current backlight levels, duty cycles, ABM control, ACE thresholds/slopes, histogram bin controls, `HG_RESULT_1..24`, and `BL_MASTER_LOCK`. These use `_BASE_IDX 3`.
- `regDPG0..3_*`: display pattern generator controls, dimensions, colors, offset segment, status.
- `regFMT0..3_*`: output formatter clamp, dynamic expansion, bit depth, dither seeds, 4:2:0/4:2:2 controls.
- `regOPPBUF0..3_*`, `regOPP_PIPE0..3_*`, `regOPP_PIPE_CRC0..3_*`: output pixel processor buffer, pipe control, and CRC capture/result registers.
- `regDSCRM0..2_DSCRM_DSC_FORWARD_CONFIG`: DSC forwarding configuration.
- `regOPP_TOP_CLK_CONTROL`, `regOPP_ABM_CONTROL`: top-level OPP/ABM control.
- `regDC_PERFMON16_*`, `regDC_PERFMON17_*`: display perf counter/perfmon control and counter value registers.
- `regODM0..3_*`: OPTC input/global/data format/width/memory configuration for ODM paths.
- `regOTG0..3_*`: timing generator registers for horizontal/vertical totals, sync, trigger, status, CRC, interrupts, update locks, DRR, GSL, DSC start, and spare registers.
- `regHPD0..4_*`: hot-plug-detect status/control/filter registers.
- `regDP0..2_*`: DisplayPort link, stream, DPHY, secondary packet/audio, MST/MSE, DSC, ALPM, GSP, and metadata registers. `DP2` is only partially visible.
- `regDIG0..2_*`: digital encoder / HDMI / TMDS control, packet, ACR, audio, CRC, and disable/version registers. `DIG2` is truncated at the end of the chunk.

Integration role: these macros are hardware ABI constants. Driver code can combine a `reg...` offset with its `_BASE_IDX` to access the correct register aperture/base for DCN display blocks. Most visible non-ABM blocks use `_BASE_IDX 2`; ABM blocks in this range use `_BASE_IDX 3`.

Risks: editing these values manually is high risk because a single wrong offset or base index can redirect MMIO to the wrong hardware register. The repeated instance blocks have predictable-looking strides, but there are intentional gaps and ordering differences, so consumers should not derive addresses unless existing code explicitly does so. This chunk starts mid-definition and ends mid-definition, so completeness cannot be assessed from this view alone.

Study notes: treat this file as register-map data, not driver behavior. The most useful reading strategy is by hardware block prefix: ABM for backlight/histogram behavior, OPP/FMT/OTG for display pipeline timing/output, DIO/DP/DIG/HPD for connector/link handling, and PERFMON for instrumentation.

### Chunk 5: `chunk-6b3ad190e5d7-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

Partial view of an AMD DCN 3.1.5 ASIC register-offset header. The visible code is entirely preprocessor definitions mapping named display-controller hardware registers to numeric offsets plus companion `_BASE_IDX` selectors. It is data/configuration source for low-level MMIO register access, not executable logic.

Purpose:
- Provides symbolic register names for AMD display hardware blocks: DIG/HDMI/TMDS, DP link encoders, AFMT audio formatter, DME, VPG, AUX, I2C/DDC, DIO/DCIO GPIO, UNIPHY, panel power sequencing, DSC, HPO, and perf monitors.
- Lets driver code use stable symbolic names such as `regDP3_DP_LINK_CNTL` or `regDSCC0_DSCC_CONFIG0` instead of hard-coded offsets.

Important symbols/configuration:
- Repeated register groups are indexed by hardware instance:
  - `regDP3_*`, `regDP4_*`: DisplayPort link/stream, DPHY, secondary packet, MST/MSE, DSC, ALPM, GSP registers.
  - `regDIG3_*`, `regDIG4_*`: digital encoder frontend/backend, HDMI packet/audio/control, TMDS, CRC/test-pattern/status registers.
  - `regAFMT0_*` through `regAFMT5_*`: audio formatter packet controls, IEC 60958 fields, audio info, CRC, ramp, memory power.
  - `regDME0_*` through `regDME5_*`: dynamic metadata engine control and memory control.
  - `regVPG0_*` through `regVPG4_*`: video packet generator generic/ISRC/MPEG packet access and status.
  - `regDP_AUX0_*` through `regDP_AUX4_*`: DisplayPort AUX channel control/status/data/PHY/GTC sync registers.
  - `regDSCC0_*` through `regDSCC2_*`, `regDSCCIF*`, `regDSC_TOP*`: Display Stream Compression config, PPS fields, error counters, buffers, top-level controls.
  - `regPWRSEQ0_*`, `regPWRSEQ1_*`: panel power sequencing, GPIO power sequence, backlight PWM.
  - `regDC_GPIO_*`, `regDC_I2C_*`, `regDIO_*`, `regDCIO_*`: display I/O control, DDC/I2C, GPIO, clock, link, scratch, interrupt, soft reset.
  - `regDCIO_UNIPHY[0-4]_UNIPHY_MACRO_CNTL_RESERVED*`: large reserved per-UNIPHY macro-control ranges.
- `_BASE_IDX` values are mostly `2` in the DIO/DCIO/DSC region; HPO and AFMT5/DME5 visible entries use `_BASE_IDX 3`. This likely selects a register aperture/base table used by AMD register access macros.
- Address-block comments document the hardware block and base address for each group, e.g. `dce_dc_dio_dp3_dispdec`, `dce_dc_dsc0_dispdec_dscc_dispdec`, `dce_dc_hpo_hpo_top_dispdec`.

Dependencies:
- No includes or code dependencies are visible in this chunk.
- Intended consumers are other AMDGPU/DC display headers or C source using register-access macros that concatenate/use `reg...` and `..._BASE_IDX` names.
- Correctness depends on matching generated offsets to the target ASIC register map.

Integration role:
- This header is ABI/binary-tooling relevant because the constants define exact MMIO register addresses used to program display hardware.
- It supports multiple display pipeline instances by exposing duplicated register layouts at different offsets.
- The DP/DIG/AFMT/VPG/DME groupings suggest encoder/audio/packet programming paths rely on these definitions during modeset, link training, HDMI/DP audio setup, metadata packet transmission, AUX/DDC access, DSC setup, and power sequencing.

Risks:
- A wrong offset or `_BASE_IDX` can direct MMIO reads/writes to the wrong hardware register, causing display bring-up failures, link training issues, corrupt audio/metadata packets, bad power sequencing, or hangs.
- The file is highly repetitive; manual edits are error-prone. Instance-to-instance offsets follow patterns, but visible gaps and reordered registers mean simple arithmetic assumptions are risky.
- The chunk starts mid-definition (`_HDMI_ACR_32_0_BASE_IDX 2`) and ends at a truncated comment (`// ad`), so surrounding guards, includes, generator metadata, and remaining register groups are not visible.
- Reserved UNIPHY macro-control registers are exposed as symbols; using them without bitfield documentation would be risky.

Study notes:
- Treat this as generated hardware-description data. Prefer tracing how `reg*` and `_BASE_IDX` symbols are consumed by AMDGPU register macros rather than reading it as logic.
- Learn the naming pattern: `reg<instance>_<block register>` plus `reg<same>_BASE_IDX`.
- Compare paired groups such as `DP3`/`DP4`, `DIG3`/`DIG4`, `AFMT0-5`, and `DSCC0-2` to understand replicated hardware instances.
- For debugging, the address-block comments are the best landmarks; they divide the flat macro list into functional hardware blocks.

### Chunk 6: `chunk-6b3ad190e5d7-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

Partial view of a generated-style AMD DCN 3.1.5 register offset header. This chunk contains only preprocessor constants: register address offsets and matching `_BASE_IDX` values for display/audio hardware blocks. There is no executable code, structs, functions, or inline logic visible.

Purpose: provide symbolic names for MMIO/register access in AMDGPU display code. Macros such as `regDP_STREAM_ENC0_DP_STREAM_ENC_CLOCK_CONTROL`, `regDP_SYM32_ENC0_DP_SYM32_ENC_VID_MSA0`, `regAZSTREAM0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`, and `ixAZALIA_F2_CODEC_*` map hardware register names to numeric offsets or indexed-register IDs.

Important symbol groups:
- HPO DisplayPort stream encoders `DP_STREAM_ENC0` through `DP_STREAM_ENC3`, each with clock, input mux, audio, FIFO status, and spare registers.
- APG audio packet generators `APG0` through `APG3`, including control, packet, audio CRC, status, memory power, and spare registers.
- DME blocks `DME6` through `DME9`, with control and memory-control registers.
- VPG blocks `VPG6` through `VPG9`, plus preceding `VPG5` tail, for generic packets, ISRC data, MPEG info, status, and memory power.
- DP `SYM32` encoders `DP_SYM32_ENC0` through `ENC3`, covering video MSA, pixel format, SDP/GSP controls, metadata packet control, VBID, panel replay, CRC, memory power, and spare registers.
- DP link/DPHY blocks for link encoders and `DP_DPHY_SYM320/321`, including virtual-channel rate controls, SAT state, test pattern configuration, PRBS seeds, custom test symbols, error status, symbol override, and CRC registers.
- HDA/Azalia controller, endpoint, stream, codec, sink-info, CRC, and endpoint-index registers.
- Legacy VGA indexed register constants for sequencer, CRT, graphics, and attribute blocks.

Configuration pattern: each MMIO-style `reg...` macro is paired with a `reg..._BASE_IDX` macro. Values in this chunk mainly use base index `2` for DC/HPO display blocks and `3` for HDA/Azalia MMIO blocks. Indexed register names use `ix...` and do not have `_BASE_IDX` pairs in this visible section.

Dependencies: consumers depend on exact macro spelling and numeric values. The file likely pairs with separate mask/shift headers or register-access helpers, but those are not visible here. No includes are visible in this chunk; the chunk ends with `#endif`, so include guards exist outside the provided range.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can use these constants to program DCN display pipelines, HPO DP stream/link encoders, audio packet generation, Azalia HDMI/DP audio, and legacy VGA/codec indexed spaces without hard-coded numeric literals.

Risks:
- Offsets are hardware-contract values; accidental edits can silently break display, audio, link training, CRC diagnostics, or power-management behavior.
- Some register names intentionally alias the same offset, for example HDA fields sharing `0x4b7012`, `0x4b7013`, `0x4b7018`, or stream FIFO/format sharing one address. Treat these as field-level aliases, not duplicate-definition bugs.
- Repeated endpoint blocks `AZF0ENDPOINT0` through `7` and input endpoint blocks `0` through `7` are highly regular; copy/paste or generation drift would be easy to miss.
- The first visible comment appears truncated or malformed as `dressBlock: ...`, likely because this is a chunk boundary, so do not judge file formatting from that line alone.

Study notes: read this file as a register map, not as logic. The prefix indicates access domain: `reg` for direct register offsets and `ix` for indexed register IDs. The suffix `_BASE_IDX` selects the register base aperture/table used by AMDGPU register access macros. For behavior, search consumers of a specific macro name rather than this header; this file only names addresses.
