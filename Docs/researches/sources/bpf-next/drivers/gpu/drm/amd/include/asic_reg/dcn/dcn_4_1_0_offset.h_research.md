# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Chunk count: 7

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h/chunk-e2c629d86ddf-00001-of-00007_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h/chunk-e2c629d86ddf-00002-of-00007_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h/chunk-e2c629d86ddf-00003-of-00007_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h/chunk-e2c629d86ddf-00004-of-00007_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h/chunk-e2c629d86ddf-00005-of-00007_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h/chunk-e2c629d86ddf-00006-of-00007_research.md` |
| 7 | 1572864-1692308 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h/chunk-e2c629d86ddf-00007-of-00007_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e2c629d86ddf-00001-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

Partial view of an AMDGPU DCN 4.1.0 ASIC register-offset header. It is a pure C preprocessor catalog: each hardware register gets a `reg...` offset macro plus a matching `reg..._BASE_IDX` macro. There are no functions, structs, includes, or runtime logic in the visible chunk.

Purpose: provide compile-time MMIO register identifiers for display-core programming. The visible address blocks cover DCCG/display clocks, DMU/DMCUB, RBBMIF, interrupt routing/status, display power gating, display writeback, MCIF writeback, MMHUBBUB/DCHUBBUB memory paths, Azalia/HDA audio, VM contexts, HUBP/HUBPREQ/HUBPRET, cursor and metadata registers.

Important symbols/configuration:
- Header guard: `_dcn_4_1_0_OFFSET_HEADER`.
- Clock/DCCG registers: `regDENTIST_DISPCLK_CNTL`, `regDPSTREAMCLK_CNTL`, `regDCCG_GATE_DISABLE_CNTL*`, `regDPPCLK*_DTO_PARAM`, `regOTG*_PIXEL_RATE_CNTL`, `regDP_DTO*_PHASE/MODULO`.
- DMCUB control and mailbox registers: `regDMCUB_REGION*_OFFSET`, `regDMCUB_INTERRUPT_*`, `regDMCUB_INBOX*`, `regDMCUB_OUTBOX*`, `regDMCUB_SCRATCH*`, `regDMCUB_GPINT_DATAIN*`.
- Interrupt routing/status: many `regDISP_INTERRUPT_STATUS_CONTINUE*` and `reg*_INTERRUPT_DEST` macros.
- Writeback and color pipeline registers: `regDWB_*`, including CRC, gamut remap, OGAM LUT/RAM A/B regions.
- Memory/VM path registers: `regDCHUBBUB_*`, `regDCN_VM_CONTEXT*_...`, `regDCN_VM_FAULT_*`, `regDCHUBBUB_SDPIF_*`.
- Plane fetch registers: `regHUBP0_*`, `regHUBPREQ0_*`, `regHUBPRET0_*`, repeated for `HUBP1/HUBPREQ1/HUBPRET1` in the visible tail.
- Audio registers: `regAZALIA_*`, `regAZF0STREAM*_*`, `regAZF0ENDPOINT*_*`, `regAZF0INPUTENDPOINT*_*`.

Dependencies and integration role: this header has no direct textual dependencies, but it is meant to be included by AMD display driver code that expands these register names through register-access tables/macros. The `_BASE_IDX` values distinguish register spaces; identical numeric offsets can appear under different base indices, e.g. `0x004a` is used with different `BASE_IDX` values, so consumers must combine both pieces correctly.

Risks:
- Visible typo-like macro: `regPHYPLLE_PIXCLK_RESYNC_CNTL_BASE_IDX` expands to `1 1`, not a single integer token. If compiled as shown and referenced in an expression, this would be invalid C.
- This is hardware/ABI-sensitive data. Changing any offset or base index can silently redirect MMIO accesses to the wrong register.
- The chunk ends mid-token at `#define regHUBPRET1_`, but that is a chunk boundary artifact unless the full file also truncates there.
- Generated register headers are hard to review manually; pattern breaks, duplicate names, or malformed macros are the main defects to scan for.

Study notes: read this as a map, not implementation logic. Group related blocks by `addressBlock` comments, then pair every `regX` with `regX_BASE_IDX`. For driver behavior, search consumers of specific register names rather than trying to infer semantics from offsets alone.

### Chunk 2: `chunk-e2c629d86ddf-00002-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

This chunk is a generated-style AMD DCN 4.1.0 register offset header. It contains C preprocessor `#define`s mapping symbolic display-engine register names to numeric offsets, plus paired `*_BASE_IDX` macros. The visible content is data/configuration only: no functions, types, control flow, or field masks.

Important symbols are organized by commented hardware `addressBlock`s. The chunk covers parts of HUBP/HUBPREQ/HUBPRET/CURSOR blocks for instances 1-3, then DPP/CNVC/CM_CUR/DSCL/CM/DPP_TOP blocks for DPP instances 0-3. Examples include surface registers such as `regHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS`, cursor registers such as `regCURSOR0_3_CURSOR_CONTROL`, scaler registers such as `regDSCL1_SCL_HORZ_FILTER_SCALE_RATIO`, and color-management/gamma registers such as `regCM2_CM_GAMCOR_LUT_DATA`. Most visible `*_BASE_IDX` values are `2`.

The header depends only on the C preprocessor. Its integration role is to provide stable symbolic register offsets for AMDGPU DCN display code, likely used by register access macros/tables elsewhere. The comments give address-block names and base addresses, but the actual compiled interface is the macro names and numeric constants.

Risks are mostly ABI/hardware-description risks: any wrong numeric offset can program or read the wrong MMIO register. The file appears mechanically generated, so manual edits are high risk. The chunk starts and ends mid-file, so include guards, copyright, generation source, and later register definitions are not visible. There are intentional-looking address gaps and out-of-address-order sections, so consumers should not assume contiguous or sorted offsets from this chunk alone.

Study notes: read macro prefixes as hardware-instance namespaces. `HUBP*` handles plane/surface fetch configuration, `HUBPREQ*` covers request, VM, flip, prefetch, timing, and status registers, `HUBPRET*` covers return/read-line/status controls, `CURSOR0_*` covers cursor address/position/DMDATA/3DLUT controls, `DSCL*` covers scaler/filter/sharpening controls, and `CM*`/`CNVC_CFG*` cover color conversion, CSC, gamma, alpha, and HDR-related state.

### Chunk 3: `chunk-e2c629d86ddf-00003-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

This chunk is a generated-style AMD DCN 4.1.0 register-offset header. It contains only preprocessor constants mapping symbolic register names to numeric offsets and matching `*_BASE_IDX` values. The visible region is focused on display pipeline color/gamma, DPP top, MPC/MPCC, OGAM, and MCM blocks.

Important symbol groups:

- `regCM3_CM_*`: color-management/gamma-correction registers for CM instance 3, including `GAMCOR` LUT index/data/control, RAM A/B region programming, HDR multiplier, memory power, dealpha, coefficient format, and debug index/data. These use `BASE_IDX 2`.
- `regDPP_TOP3_*`: DPP top control, soft reset, CRC values/control, and host-read control for DPP top instance 3. These also use `BASE_IDX 2`.
- `regMPCC0_*` through `regMPCC3_*`: MPCC blender/compositor controls, top/bottom selectors, OPP routing, gains, background color, memory power, and status. These use `BASE_IDX 3`.
- `regMPC_*` and `regADR/CFG/CUR_VUPDATE_LOCK_SET*`: MPC-level clock/reset/CRC/host-read/pending-status and update-lock routing registers, plus HUBP 3DLUT fast-load config/bias-scale entries.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*`: per-MPCC output gamma blocks with LUT index/data/control, RAM A/B segmented curve programming, and gamut-remap coefficient registers.
- `regMPCC_MCM0_*` through partial `regMPCC_MCM3_*`: movable color-management blocks containing shaper LUTs, 3DLUT controls/data, 1DLUT controls/data, first/second gamut-remap matrices, memory power, and 3DLUT fast-load status/select for earlier instances.

Dependencies are implicit rather than expressed through includes or types: consumers must use these macro names with AMDGPU/DCN register access helpers and matching mask/shift definitions from other generated headers. The `*_BASE_IDX` constants appear to select the register base/address space index used by those helpers; using the wrong base index would address the wrong hardware block even if the offset is correct.

Integration role: this header is ABI/binary-tooling-relevant because these numeric offsets define MMIO/register programming for a specific ASIC generation. Higher-level DCN display code likely builds register tables from these macros to initialize gamma curves, LUTs, color matrices, memory power states, CRC/debug paths, blending, and update locks.

Risks and cautions:

- The chunk begins and ends mid-file; the first visible line is a dangling `0x11b9`, and the final macro `regMPCC_MCM3_MPC_MCM_SECOND_GAMUT_REMAP_C23_C24_A_BASE_IDX` is truncated with no value visible.
- The file has dense repeated patterns. Copy/paste or generator errors would be hard to detect visually, especially across instance offsets such as OGAM0-3 and MCM0-3.
- Offsets are hardware contracts. Renaming or renumbering a macro is not a refactor unless the hardware spec/generator source changes.
- Many register families have paired RAM A/B and RGB channel variants; callers must preserve channel/order semantics when mapping tables.

Study notes: treat this as data, not logic. The useful structure is in the naming convention: block instance (`CM3`, `DPP_TOP3`, `MPCC_MCM2`), functional unit (`OGAM`, `MCM`, `3DLUT`, `1DLUT`, `GAMUT_REMAP`), register purpose, and base index. When reading driver code that uses these constants, verify both the register macro and its `*_BASE_IDX` travel together.

### Chunk 4: `chunk-e2c629d86ddf-00004-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

This chunk is a generated AMD DCN 4.1.0 register-offset header. It contains only preprocessor constants mapping hardware register symbolic names to register offsets plus matching `_BASE_IDX` values. The visible range covers display pipeline blocks around MPC output color processing, ABM backlight logic, OPP formatting/output, OPTC timing, DisplayPort/HDMI digital output, and part of DP2.

Important symbols are the `reg...` macros. Each register has a paired `reg..._BASE_IDX` macro, usually `3` for the early MPC/ABM blocks and `2` for OPP/OPTC/DIO blocks in this chunk. Consumers likely use these macros with AMDGPU/DC register access helpers that combine a register offset and base index to read/write MMIO fields. There are no functions, structs, enums, include directives, or conditional compilation visible here.

The file is organized by `// addressBlock:` comments. Notable visible groups include:
- `dcn_dcec_mpc_mpc_ocsc_dispdec`: MPC output muxing, denorm clamp registers, output CSC modes and coefficient registers for outputs 0-3, plus OCSC debug index/data.
- `dcn_dcec_opp_abm0..3_dispdec`: ABM/backlight PWM, ambient/user/target/current levels, ACE controls, histogram/luma statistics, sample rates, bin shift controls, result index/data, and master lock.
- `dcn_dcec_opp_dpg/fmt/oppbuf/opp_pipe/opp_pipe_crc0..3_dispdec`: display pattern generator, formatter clamp/bit-depth/dither/420/422 controls, output buffer controls, OPP pipe controls, and pipe CRC result registers.
- `dcn_dcec_opp_dscrm0..3_dispdec` and `opp_top`: DSC forward config, OPP clock and ABM top-level control.
- `dcn_dcec_optc_odm0..3_dispdec`: ODM/OPTC input global/data-format/width/clock/memory registers.
- `dcn_dcec_optc_otg0..3_dispdec`: large repeated timing generator register sets for totals, blanking, sync, triggers, status, stereo, snapshots, interrupts, CRC windows/data, global sync, DRR, p-state, and spare registers.
- `dcn_dcec_dio_dp0..2_dispdec` and `dig0..1`: DisplayPort link/video/secondary packet/MST/ALPM/symbol-count registers and HDMI/TMDS/DIG front-end/back-end/HDCP/audio/infoframe registers.

Dependencies are implicit: this header is meaningful only alongside matching bitfield/mask headers and AMD display driver code that knows the DCN 4.1.0 register layout. It is ABI/binary-tooling relevant because the numeric offsets encode the hardware MMIO contract. Any incorrect value can make the kernel program the wrong register.

Integration role: this is a low-level address map for ASIC-specific display support. Higher-level driver tables likely select this header for DCN 4.1.0 hardware and pass these macro names into generated register lists or block-specific initialization code. The repeated numbered blocks indicate hardware instances; for example `OTG0` starts at `0x1b2a`, `OTG1` at `0x1baa`, `OTG2` at `0x1c2a`, and `OTG3` at `0x1caa`.

Risks and study notes:
- This is generated-style data; manual edits are high risk and should be validated against the authoritative register database.
- Repeated instance blocks are similar but not always perfectly dense; gaps exist, so deriving offsets arithmetically without checking each macro would be unsafe.
- `_BASE_IDX` differs by subsystem in this chunk, so consumers must preserve the paired base index rather than assuming one global base.
- The chunk begins mid-file and ends mid-DP2 block, so file guards, includes, earlier register ranges, and the rest of DP2/DIG instances are not visible.

### Chunk 5: `chunk-e2c629d86ddf-00005-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

This chunk is a partial hardware register-offset header for AMD DCN 4.1.0 display blocks. It contains only preprocessor `#define`s mapping symbolic register names to numeric offsets plus companion `*_BASE_IDX` macros. There is no executable code in this view.

Purpose:
- Provides register address constants for display-engine programming in the AMD DRM driver.
- Organizes offsets by `addressBlock` comments, with visible blocks for DP/DIG, HDMI/TMDS, AFMT audio, VPG/DME packets, DC I2C, DIO/DCIO, GPIO, UNIPHY, power sequencing, DSC, DCOH AUX/HPD/PHY mux, and the beginning of HPO.
- Most visible registers use `*_BASE_IDX 2`; the visible HPO registers use `*_BASE_IDX 3`.

Important symbols/configuration:
- DisplayPort stream/link blocks: `regDP2_*`, `regDP3_*` cover link control, pixel format, MSA timing, DPHY training/CRC/scrambling, secondary packets, MSE/MSO, ALPM, symbol counters, and panel replay control.
- DIG encoder blocks: `regDIG2_*`, `regDIG3_*` include front-end/back-end enable/clock controls, HDMI packet controls, ACR/audio registers, HDCP I2C controls, TMDS controls, and version registers.
- AFMT/VPG/DME blocks: `regAFMT0_*` through `regAFMT3_*`, `regVPG0_*` through `regVPG3_*`, and `regDME0_*` through `regDME3_*` provide audio formatter, generic packet, and metadata-engine registers.
- I2C/GPIO/HPD/AUX: `regDC_I2C_*`, `regDC_GPIO_*`, `regDP_AUX0_*` through `regDP_AUX3_*`, and `regHPD0_*` through `regHPD3_*` cover DDC/I2C transactions, GPIO pads, AUX channel control/status, and hotplug interrupt/control registers.
- DSC blocks: `regDSC_TOP0_*` through `regDSC_TOP3_*`, `regDSCCIF*`, and `regDSCC*` define DSC top, interface, PPS config, status, interrupt, power, error, fullness, and debug registers.
- UNIPHY blocks expose many `regDCIO_UNIPHY{0..3}_UNIPHY_MACRO_CNTL_RESERVED{0..57}` offsets, indicating reserved PHY macro control address space is still named for register-table use.

Dependencies:
- This chunk has no includes or type dependencies visible.
- Consumers depend on exact macro names and values, typically through AMD display register tables and register access helpers elsewhere.
- The file likely pairs with separate mask/shift headers, but that is not visible in the chunk.

Integration role:
- Acts as an ABI-like contract between driver code and DCN 4.1.0 hardware register layout.
- Enables code to address repeated hardware instances by symbolic block/register names while preserving per-block base index information.
- The repeated DP/DIG/AFMT/VPG/DME/DSC patterns suggest instance-specific register tables are assembled from these macros elsewhere.

Risks:
- Any incorrect offset or `BASE_IDX` can cause reads/writes to the wrong hardware register, affecting display bring-up, link training, audio packets, AUX/DDC, HPD handling, DSC, power sequencing, or PHY control.
- The chunk starts mid-file and ends mid-HPO block, so include guards, generation metadata, earlier DP2 definitions, later HPO registers, and consistency with neighboring files are not visible.
- Many registers are sequential, but there are intentional gaps; automated edits must preserve gaps rather than renumbering.
- Reserved UNIPHY symbols should not be treated as semantically understood registers without matching documentation or mask definitions.

Study notes:
- Read this as data, not logic: the meaningful structure is naming convention plus address-block grouping.
- For debugging, match a register by instance prefix first (`DP3`, `DIG2`, `AFMT1`, `DSCC0`, etc.), then by functional suffix.
- `*_BASE_IDX` is as important as the offset; visible DCN/DIO/DCIO/DSC blocks mostly use base index `2`, while HPO begins with base index `3`.
- Do not derive register behavior from names alone; bit meanings are not present in this offset header.

### Chunk 6: `chunk-e2c629d86ddf-00006-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

Partial generated-style register offset header for AMD DCN 4.1 display hardware. This chunk maps symbolic register names to numeric offsets plus companion `*_BASE_IDX` selectors used by register access code to choose the correct MMIO/register base.

Important visible register groups include HPO HDMI blocks (`HDMI_LINK_ENC`, `HDMI_FRL_ENC`, `HDMI_STREAM_ENC`, `HDMI_TB_ENC`), HDMI audio/infoframe helpers (`AFMT4`, `VPG4`, `DME4`), DisplayPort stream/link/PHY blocks for instances 0-3 (`DP_STREAM_ENC*`, `APG*`, `DME5-8`, `VPG5-8`, `DP_SYM32_ENC*`, `DP_LINK_ENC*`, `DP_DPHY_SYM32*`), low-power/display control (`DLPC_*`), DP CSS/PHY transmitter blocks (`DPCSSYS_CR*`, `RDPCSTX*`), HDA/Azalia controller and stream descriptors, and several indirect debug-index macros prefixed with `ix`.

Dependencies are implicit: this file is not standalone logic, but a hardware ABI map consumed by AMD DRM/DCN code and likely paired with mask/shift headers and register access macros elsewhere. The visible pattern is `regNAME` for register offsets and `regNAME_BASE_IDX` for address-space selection. `ix...` symbols appear to be indirect debug register indices rather than normal MMIO offsets.

Integration role is low-level and brittle: display/audio/link encoder code can refer to stable symbolic names instead of hard-coded numbers. Repeated instance blocks show predictable per-instance layouts, especially DP stream encoder, APG, VPG, DME, SYM32 encoder, DPHY, RDPCSTX, and Azalia stream descriptors. Some different symbols intentionally share the same numeric offset, representing aliased or packed registers such as HDA CORB/RIRB fields and stream descriptor `FIFO_SIZE`/`FORMAT`.

Risks: any incorrect numeric value or `BASE_IDX` can silently target the wrong hardware register. Duplicate offsets are normal here, so deduplication or “cleanup” would be unsafe without hardware docs. The chunk starts and ends mid-file, with the final visible line truncated at `#define ixMPCC_MCM3_ID10`, so syntax and include guards cannot be assessed from this view. Manual edits should be avoided unless regenerated or checked against the authoritative register database.

Study notes: read this as data, not behavior. The address-block comments are the best map for grouping symbols by hardware unit. For debugging register access, verify both the symbolic register and its `*_BASE_IDX`; matching the offset alone is not enough.

### Chunk 7: `chunk-e2c629d86ddf-00007-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

This chunk is a generated-style AMD DCN 4.1.0 register-offset header. It contains only preprocessor constants mapping symbolic indirect-register names to numeric offsets. The visible section covers display debug, Azalia/HD-audio codec/control, stream latency/FIFO counters, and endpoint/input-endpoint register blocks.

Important symbols/configuration:
- `ixOTG{0..3}_OTG_DBG_DATA{1..10}`, `ixOTG*_OTG_SCL_INTERFACE`, `ixOTG*_OTG_DOUT_INTERFACE_*`: OTG debug indirect offsets for multiple timing generators.
- `ixDCIO_DEBUG_ID`, `ixDCIO_DEBUG1B` through `ixDCIO_DEBUG22`: DCIO debug offsets, appearing within the OTG2 debug area in this chunk.
- `ixAZALIA_F2_CODEC_*`: function-group 2 codec converter, pin-control, sink-info, audio-descriptor, multichannel, lipsync, HBR, channel-status, LPIB, and keepalive offsets.
- `ixAUDIO_DESCRIPTOR{0..13}` and `ixSINK_DESCRIPTION{0..17}`: indexed descriptor/sink-info data windows.
- `ixAZALIA_INPUT_CRC*` and `ixAZALIA_CRC*`: per-channel CRC result offsets for channels 0-7.
- `ixAZF0STREAM{0..15}_AZALIA_*`: repeated stream-indirect offsets for FIFO size and latency accounting.
- `ixAZF0ENDPOINT{0..7}_AZALIA_F0_*`: repeated output endpoint codec/pin-control register maps.
- `ixAZF0INPUTENDPOINT{0..7}_AZALIA_F0_*`: repeated input endpoint register maps.
- The file ends with `#endif`; the include guard start is outside this chunk.

Dependencies are purely textual/preprocessor-level: consumers include this header to use stable names instead of raw constants when accessing ASIC registers. No functions, structs, types, inline code, or runtime dependencies are visible here.

Integration role: this header is part of AMDGPU DRM display hardware programming. The `ix*` constants are likely paired with register access macros elsewhere that select an address block/index and read or write the corresponding indirect register. The repeated endpoint/stream blocks encode a hardware layout convention: many instances share identical local offsets but receive instance-specific symbol prefixes.

Risks:
- These constants are ABI/hardware-contract sensitive; changing a value or prefix can silently break register programming.
- Duplicate-looking values are intentional because each address block has its own indirect namespace; consumers must use the correct block selector.
- The chunk begins mid-definition (`_MPCC_MCM_R2F_3DLUT`), so earlier MPCC/MCM context is unavailable.
- `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `_AUDIO_DESCRIPTOR_DATA` both map to `0x3776`, which may be an intentional alias but should be treated carefully by tooling that assumes one name per offset.

Study notes: read this as data, not logic. The useful structure is the address-block comment followed by namespaced `#define`s. For compiler or parser exercises, this file is a good stress case for large macro tables, repeated symbol families, long identifiers, hex literals, and generated hardware headers with no semantic declarations beyond macros.
