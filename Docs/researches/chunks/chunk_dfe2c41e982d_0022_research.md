# Chunk Research: chunk_dfe2c41e982d_0022

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 51595-54034

## Scope

This chunk is a generated DCN 3.1.4 register shift/mask header segment. It provides preprocessor constants for bitfield shifts and masks only; it does not define functions, structs, executable logic, or storage. The visible API is the macro namespace consumed by AMDGPU/DC display register access helpers elsewhere.

The chunk starts in the middle of DWB OGAM RAMA region macros, then covers DWB OGAM RAMB, DCHVM, HPO DisplayPort stream/audio/metadata/video-packet/symbol/link/DPHY encoder instance 0, and the same family for encoder instance 1 through the `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` comment at the requested end line.

## API Surface

- `DWB_OGAM_RAMA_REGION_30_31` and `DWB_OGAM_RAMA_REGION_32_33` expose the tail of RAM A output gamma region LUT offset and segment-count fields. Each paired region register packs an even region at bits 0-14/12-14 and an odd region at bits 16-30/28-30.
- `DWB_OGAM_RAMB_*` defines RAM B output gamma programming fields for B/G/R channels: start value and start segment, start base/slope, end base/end/slope, channel offset, and paired region descriptors for regions 0 through 33. Masks show 18-bit start/base/slope style fields, 19-bit offsets, 16-bit end/slope packing, and 9-bit LUT offsets plus 3-bit segment counts for each region.
- `DCHVM_*` exposes host-VM/display HVM controls: init request, dummy register, clock gating/clock-request modes, GPU VM retention memory power request/status, RIOMMU prefetch request/power status, and RIOMMU active/prefetch-done status.
- `DP_STREAM_ENC0_*` and `DP_STREAM_ENC1_*` expose HPO DP stream encoder controls: stream encoder clock enable/status on `DISPCLK`, `SOCCLK`, `DPSTREAMCLK`, and `SYMCLK32`; pixel/audio stream source mux selects; clock ramp adjuster FIFO enable/reset/read level/read clock source/reset-done/active/error state; FIFO calibration/overwrite controls; and spare registers.
- `APG0_*` and `APG1_*` expose audio packet generator controls: reset/reset done, enable, DP audio stream ID, channel-count override, debug audio generation, ACP/audio-info source selection, audio CRC control/result, APG status, output active, memory power controls, and spare registers.
- `DME5_*` and `DME6_*` expose metadata engine controls for HPO streams 0 and 1: HUBP requestor ID, metadata engine enable, stream type, double-buffer pending/taken/clear/disable, transmission missed status/clear, and memory power controls.
- `VPG5_*` and `VPG6_*` expose video packet generator controls for generic SDP data: indexed generic packet access, four-byte data payload writes, frame-update and immediate-update bits for generic packets 0-14 plus matching pending bits, generic lock/conflict status, VPG memory power, ISRC indexed data, and MPEG info fields.
- `DP_SYM32_ENC0_*` and `DP_SYM32_ENC1_*` expose symbol32 encoder controls: enable/reset/reset-done, pixel-to-symbol FIFO controls, double-buffer controls for MSA and pixel format, pixel encoding/component depth, MSA payload registers 0-8, HBLANK minimum symbol width, GSP SDP controls 0-14, SDP/audio/metadata controls, MSA/VBID timing line controls, video stream enable/defer/status, panel replay optimization, video CRC controls/results/status, memory power, and spare registers.
- `DP_LINK_ENC0_*` and `DP_LINK_ENC1_*` expose link encoder clock enable/on-`SYMCLK32` status and spare fields.
- `DP_DPHY_SYM320_*` and `DP_DPHY_SYM321_*` expose DPHY symbol32 controls for two instances: DPHY enable/reset, precoder enable, mode, lane count, status/current mode/rate and SAT pending state, SAT update trigger, VC rate controls 0-3, SAT VC allocation/status 0-3, test pattern config/seeds/custom words, protocol error status, per-stream symbol override, and CRC config/status/count fields. The requested chunk ends at the `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` comment, so the visible CRC status/count macros for this block continue past the nominal line range.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register order:

1. Complete the previous OGAM RAMA/RAMB gamma region table.
2. Define DCHVM control/status masks.
3. Define HPO DP stream encoder 0 support blocks: stream encoder, APG0, DME5, VPG5, SYM32 encoder 0, link encoder 0, and DPHY SYM320.
4. Define HPO DP stream encoder 1 support blocks: stream encoder, APG1, DME6, VPG6, SYM32 encoder 1, link encoder 1, and DPHY SYM321.

Consumers impose sequencing outside this header, for example reset before enable, wait for reset-done/status bits, program double-buffered SDP/MSA/pixel-format fields, and poll pending bits. This chunk only supplies the bit positions and masks used by those external sequences.

## State

No C state is declared here. The macros describe hardware register state:

- Gamma RAM state for DWB OGAM RAMB and the tail of RAMA includes per-channel start/end/offset values and piecewise region segmentation.
- DCHVM state includes host VM init/prefetch requests, clock gating modes, memory retention power state, and RIOMMU activity.
- Stream/audio/video packet state includes clock enables, mux selections, FIFO reset/calibration/status, APG enable/status/CRC state, DME metadata buffer handoff state, VPG packet update pending bits, and generic packet conflict status.
- Symbol/link/DPHY state includes stream enable/status, packet scheduler controls, video CRC results, memory power state, lane/mode/status fields, SAT VC allocation, test pattern settings, error flags, symbol override fields, and DPHY CRC values.

Several fields are status or clear-style bits (`*_RESET_DONE`, `*_PENDING`, `*_STATUS`, `*_CLR`, `*_DONE_CLEAR`, `*_TRANSMISSION_MISSED_CLR`, `*_CONFLICT_CLR`). Misclassifying them as ordinary persistent configuration bits in callers can lead to stale status, missed handshakes, or unintentionally cleared events.

## Dependencies

- Depends on C preprocessor inclusion by DCN register access code. There are no local includes in this chunk, but these macro names are normally paired with address definitions from sibling generated headers and with register access helper macros that combine `*_SHIFT` and `*_MASK`.
- The address block comments map macro families to hardware IP blocks: `dce_dc_dchvm_hvm_dispdec`, `dce_dc_hpo_dp_stream_enc{0,1}_dispdec`, `dce_dc_hpo_dp_stream_enc{0,1}_apg_apg_dispdec`, `dce_dc_hpo_dp_stream_enc{0,1}_dme_dme_dispdec`, `dce_dc_hpo_dp_stream_enc{0,1}_vpg_vpg_dispdec`, `dce_dc_hpo_dp_sym32_enc{0,1}_dispdec`, `dce_dc_hpo_dp_link_enc{0,1}_dispdec`, and `dce_dc_hpo_dp_dphy_sym32{0,1}_dispdec`.
- Instance numbering is not one-to-one across blocks: stream/APG/SYM32/link/DPHY use instance 0 or 1, while DME/VPG use `DME5`/`VPG5` for stream encoder 0 and `DME6`/`VPG6` for stream encoder 1. Consumers must preserve those generated names rather than deriving them with a simple shared index.

## Risks

- This file is generated hardware definition data. Manual edits risk breaking register programming across the AMD display driver and should be avoided unless the source generator or hardware spec also changes.
- Bitfield widths are encoded only by masks. Callers must clamp values before shifting; for example many selector fields are 3 bits, many line-number fields occupy bits 16-31, DPHY VC rate splits 25-bit `Y` plus 7-bit `X`, and OGAM region entries pack two region descriptors per register.
- Many repeated blocks differ only by instance prefix. Copy/paste or macro-generation mistakes can silently target the wrong hardware instance, especially around `VPG5` versus `VPG6`, `DME5` versus `DME6`, and `DP_DPHY_SYM320` versus `DP_DPHY_SYM321`.
- Some field names include generated spelling quirks such as `CONFLICT_OCCURED`. Callers and research reports should use the exact generated spelling when referring to macro names.
- The requested range cuts across block boundaries. Line 51595 begins after the start of `DWB_OGAM_RAMA_REGION_30_31`, and line 54034 stops at the `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` comment before its in-range macros are visible. Adjacent chunks are needed for complete per-block coverage.

## Unresolved Cross-Chunk References

- Previous chunk: earlier DWB OGAM RAMA start/base/slope/end/offset fields and RAMA regions before 30 are outside this range. The first in-range macros are the tail of `DWB_OGAM_RAMA_REGION_30_31`, so the owning address block and the complete RAMA table are unresolved here.
- Next chunk: `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` and `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_COUNT` definitions continue after line 54034, followed by the start of HPO DP stream encoder 2. The full DPHY SYM321 CRC status/count API is only partially visible at this chunk boundary.
- External code references: actual register addresses, enum values for encoded fields, hardware programming order, polling timeouts, and reset/enable semantics are not present in this shift/mask header and must be resolved from sibling address headers, DCN HPO stream/link encoder code, or hardware documentation.
