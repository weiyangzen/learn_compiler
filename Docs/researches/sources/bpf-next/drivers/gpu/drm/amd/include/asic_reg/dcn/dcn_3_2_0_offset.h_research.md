# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h/chunk-a57b221f6bef-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h/chunk-a57b221f6bef-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h/chunk-a57b221f6bef-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h/chunk-a57b221f6bef-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h/chunk-a57b221f6bef-00005-of-00006_research.md` |
| 6 | 1310720-1492919 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h/chunk-a57b221f6bef-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a57b221f6bef-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

This is a generated-style AMDGPU DCN 3.2.0 register offset header. It contains only preprocessor definitions mapping symbolic register names to numeric offsets plus paired `*_BASE_IDX` values. The visible chunk starts at the file header and include guard `_dcn_3_2_0_OFFSET_HEADER`, then enumerates many display-core address blocks.

Important symbols are all `#define` constants, grouped by `// addressBlock:` comments. Visible groups include DCCG clock/control registers, DMU/RBBMIF interrupt and timer registers, DMCUB firmware interface registers, display writeback (`DWB`/`MCIF_WB`) registers, VGA compatibility registers, MMHUBBUB/DCHUBBUB memory and arbitration registers, Azalia/HDA audio registers, DCN VM context registers, and HUBP/HUBPREQ/HUBPRET/cursor register sets for at least pipe 0 and pipe 1. Each register has a raw offset such as `regDENTIST_DISPCLK_CNTL 0x0064`, and a base-index selector such as `regDENTIST_DISPCLK_CNTL_BASE_IDX 1`.

Dependencies are implicit: this header is meant to be included by AMD display driver code that uses register-name macros to build register tables or MMIO accessors. It does not include other headers and defines no types, functions, enums, structs, or inline logic. The `_BASE_IDX` values are important integration data because the same offset can appear with different base-index spaces, visible in examples like VGA registers and DCCG-related blocks.

Its integration role is ABI/binary-tooling-relevant: these constants encode hardware MMIO layout for DCN 3.2.0 ASICs. Driver code using the wrong offset or base index would read or write the wrong hardware register. Repeated patterned blocks, such as `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`, stream/index/data pairs for Azalia streams, endpoint pairs, and HUBP pipe variants, are likely consumed by per-instance register-list macros elsewhere.

Risks are mainly correctness and maintainability risks from generated register data. Duplicate numeric offsets are intentional in some register windows, for example VGA aliases like `regATTRDW`, `regATTRX`, `regATTRDR`, and related legacy VGA names sharing offsets. Manual edits would be high risk because the semantic meaning depends on hardware documentation and paired base indexes. The chunk ends mid-definition at `regCURSOR0_1_DMDAT`, so the file is incomplete in this view and no conclusion should be drawn about closing guards or later register coverage.

Study notes: read this as a hardware register map, not as executable C logic. Track three things together: address block comment, `reg...` offset, and `reg..._BASE_IDX`. The repeated suffixes reveal functional areas: `CNTL/CONTROL` for control registers, `STATUS` for status, `INTERRUPT` for interrupt routing/state, `ADDR/HIGH/MSB/LSB` for 64-bit address programming, `PWR` for power gating, `DTO` for clock dividers, and `WATERMARK/TTU/PREFETCH` for display memory timing.

### Chunk 2: `chunk-a57b221f6bef-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

Partial header chunk defining AMD DCN 3.2.0 display register offsets as C preprocessor macros. It contains no executable code, types, includes, or tests in the visible range. The file is register-map source: each `reg...` macro maps a named hardware register to a hex offset, paired with `reg..._BASE_IDX` selecting an address-space/base index.

Important visible register families:

- `HUBP2`, `HUBP3`: surface configuration, tiling, viewport, request sizing, hubp clock/control, MALL status.
- `HUBPREQ2`, `HUBPREQ3`: surface pitch/address/meta-address, flip control, VM/TTU/QoS, prefetch, vblank/flip/nominal timing parameters, cursor settings, status.
- `HUBPRET2`, `HUBPRET3`: return path control, memory power, read-line control/status, interrupts.
- `CURSOR0_2`, `CURSOR0_3`: cursor surface address, size, position, hotspot, stereo, memory power, DMDATA controls.
- `DPP0` through `DPP3`: repeated display pipe processor blocks:
  - `CNVC_CFG*`: pixel format, format control, FP bias/scale, color keying, pre-CSC matrices, degamma/realpha.
  - `CNVC_CUR*`: cursor color/control conversion registers.
  - `DSCL*`: scaler coefficient RAM, scale ratios/init values, overscan, recout/MPC size, line buffer, memory power.
  - `CM*`: color management, post-CSC, gamut remap, gamma correction LUT and RAM A/B region tables, HDR multiplier, memory power, debug.
  - `DPP_TOP*`: DPP control, reset, CRC, host read control.
- `MPC` / `MPCC0` through `MPCC3`: compositor plane selection, OPP routing, blending/gain/background, update lock, memory power/status.
- `MPC_CFG`: clock/reset/CRC, bypass background, pending status, vupdate lock sets, DWB mux.
- `MPCC_OGAM0`: output gamma LUT/RAM A/B region registers plus gamut remap coefficients; chunk ends at start of `MPCC_OGAM1`.

Dependencies are implicit: consumers need matching bitfield/mask headers and MMIO access helpers elsewhere. In this chunk, `*_BASE_IDX` is `2` for the DCN/DPP/HUBP-style blocks and `3` for MPC/MPCC blocks, so register access code must combine the offset with the correct base table.

Integration role: this header provides compile-time symbolic names for the AMD DRM display driver’s DCN 3.2.0 hardware programming paths. The repeated instance layout lets higher-level code address pipe-specific blocks by choosing `0`, `1`, `2`, or `3` suffixed macros.

Risks: these constants are hardware ABI. A wrong hex offset or base index can direct reads/writes to the wrong MMIO register. The chunk starts and ends mid-file, so surrounding guard macros, generated-file metadata, earlier/later instances, and related mask definitions are not visible. Apparent gaps in offsets should be treated as reserved or unavailable registers, not omissions to fill manually.

Study notes: read this as a generated register map, not hand-authored logic. The naming hierarchy encodes subsystem, instance, and register purpose: `regCM2_CM_GAMCOR_LUT_DATA` means color-management block for DPP instance 2, gamma-correction LUT data register. Repetition across instances is the main consistency signal; differences in base address comments and offset ranges identify physical block placement.

### Chunk 3: `chunk-a57b221f6bef-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

This chunk is a generated-style AMD DCN 3.2 register offset header. It defines preprocessor constants mapping display hardware register names to numeric offsets plus paired `_BASE_IDX` constants. The visible region covers parts of MPC/MPCC color-management blocks, OPP output-processing blocks, ABM backlight/adaptive brightness blocks, DPG display pattern generator blocks, formatter blocks, output buffers, pipe controls, and pipe CRC registers.

Important symbol groups:

- `regMPCC_OGAM1_*`, `regMPCC_OGAM2_*`, `regMPCC_OGAM3_*`: MPCC output gamma blocks with LUT control/data/index registers, `RAMA`/`RAMB` segmented curve registers, per-channel RGB start/end/offset controls, and gamut remap coefficient registers.
- `regMPCC_MCM0_*` through `regMPCC_MCM3_*`: MPCC multi-color-management blocks, including shaper LUTs, 3D LUT access/control registers, 1D LUT programming registers, RAMA/RAMB region tables, and `MPCC_MCM_MEM_PWR_CTRL`.
- `regMPC_OUT[0-3]_*`: MPC output mux, denorm/clamp, and output CSC coefficient/mode registers.
- `regABM0_*` through `regABM3_*`: adaptive backlight management registers for PWM/user/ambient/current/target levels, ACE controls, luma statistics, histogram bins/results, and master lock.
- `regDPG[0-2]_*`, `regFMT[0-2]_*`, `regOPPBUF[0-1]_*`, `regOPP_PIPE[0-1]_*`, `regOPP_PIPE_CRC[0-1]_*`: OPP-side test pattern, formatter, buffer, pipe, and CRC register offsets.

Dependencies and integration role: this header provides constants consumed by AMDGPU/DC display code that performs MMIO register access through register tables/macros. The numeric offsets are ABI/hardware-contract data: driver logic elsewhere likely combines these offsets with base-index/address-space handling to read/write specific DCN hardware blocks.

Configuration pattern: every visible register has a paired `_BASE_IDX`; most MPC/MPCC/MCM/ABM entries use base index `3`, while OPP-side DPG/FMT/OPPBUF/pipe/CRC entries use base index `2`. Address-block comments document logical hardware block names and relative base addresses, but the macros themselves expose flattened offsets.

Risks: hand-editing this file is high risk because a single wrong hex offset or base index can redirect MMIO to the wrong hardware register. Repeated block patterns make copy/paste drift hard to spot. The chunk starts and ends mid-file, so include guards, generation metadata, and later `FMT2` continuation are not visible here.

Study notes: read these symbols as hardware register names, not functions. The suffix structure encodes instance number and feature area: for example `MPCC_OGAM2_*` is OGAM instance 2, while `MCM3_*` is MCM instance 3. The `RAMA`/`RAMB` sequences and numbered `REGION_0_1` through `REGION_32_33` macros indicate table-style programming of piecewise LUT regions.

### Chunk 4: `chunk-a57b221f6bef-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

This chunk is part of an AMDGPU DCN 3.2.0 ASIC register offset header. It defines preprocessor constants mapping symbolic display-engine register names to numeric register offsets, plus matching `_BASE_IDX` constants. The visible chunk is data-only C header content: no functions, structs, includes, or conditional compilation appear here.

Important visible register groups include:

- OPP/FMT pipeline registers for instances 2 and 3: `regFMT2_*`, `regFMT3_*`, `regOPPBUF2_*`, `regOPPBUF3_*`, `regOPP_PIPE*_OPP_PIPE_CONTROL`, and `regOPP_PIPE_CRC*_*`.
- Display pattern generator and DSC routing: `regDPG3_*`, `regDSCRM0_DSCRM_DSC_FORWARD_CONFIG` through `regDSCRM3_*`.
- Output pixel timing/controller blocks: `regODM0_*` through `regODM3_*`, and extensive `regOTG0_*` through `regOTG3_*`.
- Misc OPTC and hot-plug-detect blocks: `regGSL_SOURCE_SELECT`, `regOPTC_CLOCK_CONTROL`, `regODM_MEM_PWR_*`, `regHPD0_*` through `regHPD4_*`.
- DisplayPort and digital encoder blocks: `regDP0_*` through `regDP4_*`, and `regDIG0_*` through partial `regDIG4_*`.

All visible `_BASE_IDX` values are `2`, so consumers likely combine these symbolic offsets with a base-indexed register access mechanism. The repeated instance patterns are important: OTG instances advance by register-index strides such as `0x1b2a`, `0x1baa`, `0x1c2a`, `0x1caa`; DP instances advance from `0x2108` to `0x2208`, `0x2308`, etc.; DIG instances similarly occupy paired address regions before each DP block.

Dependencies are purely preprocessor-level. This header is intended to be included by AMD display driver code that performs MMIO/register access using these `reg...` symbols. The comments label hardware address blocks and base addresses, which are documentation for the generated register map rather than executable configuration.

Integration risk is high if edited manually: these constants are hardware ABI-like data, and a single wrong offset can send register writes to the wrong display block. The chunk also starts and ends mid-file, with the final visible line truncated at `regDIG4_HDMI_ACR_44_1`, so this partial view should not be treated as a complete register set. Study this as a generated mapping table: look for instance symmetry, gaps in offsets, and matching `_BASE_IDX` definitions when tracing display timing, HPD, DP link training, HDMI packet/audio, CRC, DSC, or ODM/OTG behavior.

### Chunk 5: `chunk-a57b221f6bef-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

This chunk is a generated-style AMD DCN 3.2 register offset header. It contains only C preprocessor constants: register symbolic names mapped to MMIO register offsets plus matching `_BASE_IDX` constants. No functions, structs, executable logic, include guards, or bitfield masks are visible in this partial view.

Important symbol groups visible here:

- DIG/AFMT/VPG/DME blocks for display encoders `DIG4`, `AFMT0..5`, `VPG0..8`, and `DME0..9`. These cover HDMI audio formatting, generic packet generation, display metadata, and memory/control registers.
- DP AUX blocks `DP_AUX0..4`, with AUX control/status/data, DPHY TX/RX control/status, GTC sync, and PHY wake control registers.
- DIO/DCIO global blocks: I2C/DDC control and transaction registers, scratch registers, DIO clock/power/link control, DCIO clock/ref clock, UNIPHY channel crossbar, pattern generator, soft reset, GPIO/DDC/HPD/AUX pad controls.
- UNIPHY macro reserved ranges for `UNIPHY0..4`, each exposing sequential `UNIPHY_MACRO_CNTL_RESERVED0..57` registers.
- Panel power sequencing and backlight PWM registers under `PWRSEQ`.
- DSC blocks `DSC0..3`, including top control/debug, DSCCIF config, DSCC config/status, PPS config registers `0..22`, error counters, rate buffer fullness, memory power, and debug bus/data.
- HPO blocks for high-performance output: HPO top, DP stream mapper, HPO HDMI stream encoder `AFMT5`/`VPG5`/`DME5`, DP stream encoders `0..3`, APG audio packet generators, DME, VPG, and `DP_SYM32_ENC0..2` 128b/132b-style stream encoder registers. The chunk ends mid-block at `dcn_dc_hpo_dp_stream_enc3_vpg_vpg_disp`.

Dependencies and integration role: downstream AMDGPU DC code likely includes this header together with matching shift/mask headers to build register tables for DCN 3.2 ASIC support. The `reg...` names are ABI-adjacent hardware interface constants: C driver code can pass them to MMIO accessor macros, while `_BASE_IDX` selects an address base aperture/index. Most visible legacy DC/DIO registers use base index `2`; HPO top/mapper and HPO HDMI AFMT/VPG/DME use base index `3`; HPO DP stream-related blocks in this chunk mostly use `2`.

Risks: correctness depends entirely on exact numeric values. A single wrong offset or `_BASE_IDX` can direct MMIO reads/writes to the wrong hardware register, causing display bring-up failures, audio/packet corruption, AUX/I2C failures, panel power sequencing issues, or GPU hangs. Repeated generated patterns also make review error-prone: similar names differ only by instance number and offset stride. The file is partial here, so do not assume surrounding guards, generation comments, or additional instances beyond what is visible.

Study notes: read this as a register map, not hand-authored control flow. Track each block by the `addressBlock` comment and instance suffix. Notice recurring per-instance strides: AFMT/VPG/DME for `0..4` are clustered around `0x20xx..0x24xx`, DP AUX instances advance through `0x1f50..0x1fd6`, DSC instances advance from `0x3000` upward, and HPO DP stream encoder groups advance around `0x3623`, `0x36f7`, `0x37cb`, and `0x389f`. For behavioral meaning, pair these offset definitions with the corresponding mask/shift header and the AMD DCN code that initializes encoder, AUX, GPIO, DSC, and HPO register tables.

### Chunk 6: `chunk-a57b221f6bef-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

Partial view of a generated AMD DCN 3.2.0 ASIC register-offset header. This chunk defines C preprocessor constants mapping display, DisplayPort, HDA/Azalia audio, VGA legacy, and PHY indirect registers to numeric offsets/indexes. It ends the header with `#endif`, so this is the tail of the file.

Important symbol groups:

- `regVPG9_*`: Video Packet Generator 9 registers for generic packet access/data, GSP update control, status, memory power, ISRC, and MPEG info.
- `regDP_SYM32_ENC3_*`: HPO DisplayPort 32-symbol encoder 3 controls, including video FIFO, MSA fields, SDP/GSP controls, audio SDP controls, metadata packet control, stream/VBID/panel replay, CRC, memory power, and spare register.
- `regDP_LINK_ENC0_*`, `regDP_LINK_ENC1_*`: HPO DP link encoder clock/spare registers.
- `regDP_DPHY_SYM320_*`, `regDP_DPHY_SYM321_*`: DP DPHY symbol32 control/status, VC rate controls, SAT VC registers, training pattern/custom pattern registers, error status, symbol override, and CRC controls.
- `regRDPCSPIPE[0-4]_RDPCSPIPE_PHY_CNTL6`: DPCS pipe PHY control register aliases for five pipes.
- `regCORB_*`, `regRIRB_*`, `regAZSTREAM[0-7]_*`: HDA/Azalia controller and output stream descriptor offsets, including DMA buffer descriptors, format, FIFO, LPIB aliases, and command/response interfaces.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: VGA indexed register constants.
- `ixAZALIA_F2_*`, `ixAZF0*`: Azalia codec/root/endpoint/input-endpoint/stream indirect register constants for converter controls, pin controls, audio descriptors, sink info, CRC channels, multichannel controls, LPIB snapshots, HBR, hot plug, status, and interrupts.
- `ixC20_PHY_CR[0-4]_*`: C20 PHY CR indirect offsets for lane VGA status and TX/RX IRQ mask registers.

Configuration pattern:

- Direct MMIO-style register macros use `reg...` names with a paired `..._BASE_IDX`.
- In this chunk, most DCN/display blocks use `_BASE_IDX 2`; HDA controller/stream registers use `_BASE_IDX 0`, while alias registers such as `regWALL_CLOCK_COUNTER_ALIAS` and stream LPIB aliases use `_BASE_IDX 1`.
- Indirect/indexed registers use `ix...` names and do not have visible `_BASE_IDX` companions in this chunk.
- Address-block comments provide hardware block names and base addresses, but the actual macros store final register offsets such as `0x38d9`, `0x36c0`, or indexed values such as `0x2706`.

Dependencies and integration role:

- This header is consumed by AMDGPU/DCN display code as a compile-time register map. Driver implementation files can refer to symbolic register names instead of hard-coded offsets.
- It likely pairs with separate mask/shift headers or register-access helper macros, but only offsets are visible here.
- ABI relevance is hardware-facing rather than userspace ABI: changing these values changes which MMIO or indexed hardware registers the driver touches.

Risks:

- These constants are extremely sensitive to generation accuracy. A single wrong offset or `_BASE_IDX` can redirect reads/writes to unrelated hardware registers.
- Many repeated endpoint/input-endpoint blocks have identical local offsets distinguished only by macro prefixes; copy/paste or generator errors would be hard to spot by review.
- Several names intentionally alias the same numeric offset, such as HDA control/status/size fields sharing `0x0001` or stream FIFO/format sharing one offset. Consumers must rely on bit fields elsewhere, not uniqueness of offsets.
- Partial chunk begins mid-context (`dec` and preceding definitions are not visible), so file-level include guards, licensing, and earlier register families cannot be assessed from this excerpt.

Study notes:

- Read macro prefixes as hardware topology: `DP_SYM32_ENC3` is one encoder instance, `DP_DPHY_SYM320/321` are DPHY instances, `AZSTREAM0-7` are stream descriptors, and `AZF0ENDPOINT0-7` are repeated codec endpoint banks.
- For register-access code, always carry both the register macro and its `_BASE_IDX` where the local accessor expects a base index.
- Treat `ix*` constants as indexed/indirect register addresses, distinct from `reg*` direct register offsets.
- The repeated Azalia endpoint sections are useful for recognizing generator structure: endpoint 0 through 7 expose the same converter, pin, descriptor, sink-info, hot-plug, LPIB, and audio-status register layout.
