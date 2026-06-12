# Chunk Research: chunk_5c252dc90f98_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`

Line range: 51951-54369

## Scope

This chunk is a generated register field shift/mask header section for AMD DCN 3.1.6 display hardware. It contains 2,127 preprocessor definitions in the requested range: 1,061 `__SHIFT` constants and 1,066 `_MASK` constants. There are no functions, structs, enums, executable statements, or include directives in this slice.

The chunk covers the tail of one `DP_SYM32_ENC1` register group, full repeated register field maps for HPO DP stream encoder instances 2 and 3, HPO DP link/DPHY instances 0 and 1, and the beginning of the `DCHVM` host-VM block. It starts and ends in the middle of larger register-block continuity.

## Visible API Surface

The API exposed by this chunk is macro-only. Each public macro name encodes:

- Hardware block and instance prefix, such as `DP_STREAM_ENC2`, `APG2`, `DME8`, `VPG8`, `DP_SYM32_ENC2`, `DP_DPHY_SYM320`, and `DCHVM`.
- Register name, separated from the field by `__`.
- Field name plus either `__SHIFT` or `_MASK`.

The macros are intended for register programming helpers elsewhere in the AMD display driver, where callers combine `_MASK` and `__SHIFT` values to read, write, set, clear, or poll hardware bitfields. This file does not define the register addresses themselves; it only defines field layout constants.

Major API families visible in this chunk:

- `DP_SYM32_ENC1_*`: tail of stream encoder 1 SDP/video/memory field definitions, starting inside `DP_SYM32_ENC_SDP_GSP_CONTROL13` and continuing through `GSP_CONTROL14`, SDP audio, metadata packet, video MSA/VBID/stream/panel replay/CRC, memory power, and spare registers.
- `DP_STREAM_ENC2_*` and `DP_STREAM_ENC3_*`: clock control, input mux, audio source select, clock-ramp adjuster FIFO status/control, and spare fields.
- `APG2_*` and `APG3_*`: audio packet generator reset/enable/debug/audio packet source/CRC/status/memory power/spare fields.
- `DME8_*` and `DME9_*`: display metadata engine control and memory power fields.
- `VPG8_*` and `VPG9_*`: generic packet access/data, generic packet frame-update and immediate-update controls, generic status, memory power, ISRC packet access/data, and MPEG info registers.
- `DP_SYM32_ENC2_*` and `DP_SYM32_ENC3_*`: full symmetric symbol encoder field maps for stream control, video FIFO/MSA/pixel format/hblank, generic SDP controls 0-14, SDP audio, metadata packet, video stream, panel replay, video CRC, memory power, and spare registers.
- `DP_LINK_ENC0_*` and `DP_LINK_ENC1_*`: link encoder clock enable and spare fields.
- `DP_DPHY_SYM320_*` and `DP_DPHY_SYM321_*`: DisplayPort DPHY/SYM32 control, status, stream allocation table update, virtual-channel rate controls, virtual-channel allocation/status fields, training pattern configuration, PRBS seed, square-pulse/custom test pattern fields, error status, symbol override, and CRC configuration/status/count fields.
- `DCHVM_*`: beginning of host VM control, dummy, clock, memory, RIOMMU control, and partial RIOMMU status definitions.

## Register Blocks and Line Boundaries

Visible address-block markers:

- Lines 52090-52144: `dce_dc_hpo_dp_stream_enc2_dispdec`
- Lines 52145-52218: `dce_dc_hpo_dp_stream_enc2_apg_apg_dispdec`
- Lines 52219-52249: `dce_dc_hpo_dp_stream_enc2_dme_dme_dispdec`
- Lines 52250-52430: `dce_dc_hpo_dp_stream_enc2_vpg_vpg_dispdec`
- Lines 52431-52939: `dce_dc_hpo_dp_sym32_enc2_dispdec`
- Lines 52940-52994: `dce_dc_hpo_dp_stream_enc3_dispdec`
- Lines 52995-53068: `dce_dc_hpo_dp_stream_enc3_apg_apg_dispdec`
- Lines 53069-53099: `dce_dc_hpo_dp_stream_enc3_dme_dme_dispdec`
- Lines 53100-53280: `dce_dc_hpo_dp_stream_enc3_vpg_vpg_dispdec`
- Lines 53281-53789: `dce_dc_hpo_dp_sym32_enc3_dispdec`
- Lines 53790-53800: `dce_dc_hpo_dp_link_enc0_dispdec`
- Lines 53801-54061: `dce_dc_hpo_dp_dphy_sym320_dispdec`
- Lines 54062-54072: `dce_dc_hpo_dp_link_enc1_dispdec`
- Lines 54073-54333: `dce_dc_hpo_dp_dphy_sym321_dispdec`
- Lines 54334-54369: `dce_dc_dchvm_hvm_dispdec`, partial at the end of the requested chunk

The first visible line is already inside `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13`; the register comment and earlier field shifts are outside this chunk. The last visible line is `DCHVM_RIOMMU_STAT0__RIOMMU_ACTIVE_MASK`; the matching `DCHVM_RIOMMU_STAT0__HOSTVM_PREFETCH_DONE_MASK` is outside this line range.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" encoded here is hardware state-machine and programming sequencing implied by bitfield names:

- Reset/status pairs exist for APG (`APG_RESET`, `APG_RESET_DONE`), FIFO reset (`FIFO_RESET`, `FIFO_RESET_DONE`), DPHY CRC (`CRC_RESET`, `CRC_DONE`), metadata double buffering (`METADATA_DB_PENDING`, `METADATA_DB_TAKEN`, clear bits), and generic packet update pending fields.
- Enable/status pairs exist across stream encoders, audio packet generators, metadata engines, DPHY links, CRC generators, video streams, and memory power blocks.
- Update-control groups distinguish deferred frame updates from immediate updates for VPG generic packet slots 0-14.
- DPHY fields expose diagnostics and test modes for lane/test-pattern selection, PRBS seeds, custom symbols, symbol override, CRC windows, and error status.

Any actual sequencing, polling, retries, locking, or MMIO access ordering is implemented by driver code outside this header.

## State Represented

The macros describe hardware register state in several categories:

- Clock and routing state: stream encoder clock enable/on bits, pixel and audio input mux source selectors, link encoder clock enable fields.
- FIFO state: clock-ramp adjuster FIFO enable/reset/read-start/read-clock fields, calibrated/min/max/average level fields, active/error/reset-done state.
- Audio packet generator state: APG reset/enable/debug generator fields, audio stream ID, channel overrides, packet sources, audio CRC configuration/result/status, HBR/audio enable status, FIFO overflow status/clear, output active state, memory power state.
- Metadata engine state: hubp requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, transmission missed status/clear, memory power state.
- Video packet generator state: generic packet byte indexing/data access, frame and immediate update requests and pending bits for 15 generic packets, generic enable/status, memory power state, ISRC data access, MPEG info payload fields.
- SYM32 video/SDP state: encoder enable/status, reset/tuning flags, video FIFO controls, MSA double buffering, pixel format/depth/compression, MSA attribute words, hblank control, GSP transmission controls and pending/deadline status, SDP stream/audio control, metadata packet scheduling, MSA/VBID scheduling, stream enable/status, panel replay optimization, video CRC control/results/status, and memory power.
- DPHY state: link enable/mode/stream count, active/hibernate/idle/fec/alt/sat status, stream allocation table update, per-VC rate fields, per-VC stream source/encryption/slot-count fields, training pattern and PRBS/custom pattern fields, error bits, symbol override fields for streams 0-3, and CRC configuration/status/count.
- DCHVM state: host VM init request, clock-gating mode controls, GPUVM retention power request/force/status fields, RIOMMU prefetch and power status fields, and partial RIOMMU status fields.

## Dependencies

This header depends on the larger generated AMDGPU register header convention:

- Register address macros are expected to live in companion `*_dcn_3_1_6_offset.h` or similarly generated files, not in this chunk.
- Consumers likely use generated register access tables and macros in AMD display code to pair register addresses with these shift/mask macros.
- Instance numbering is significant. For example, stream encoder 2 uses `APG2`, `DME8`, `VPG8`, and `DP_SYM32_ENC2`; stream encoder 3 uses `APG3`, `DME9`, `VPG9`, and `DP_SYM32_ENC3`. This mapping is implicit in names, not enforced by this header.
- DPHY/link instance naming is split: `DP_LINK_ENC0` pairs with `DP_DPHY_SYM320`, and `DP_LINK_ENC1` pairs with `DP_DPHY_SYM321`.
- Field widths must be inferred from masks. Multi-bit fields include selectors, line numbers, packet payload bytes, CRC values/counts, clock request modes, and memory power state encodings.

## Risks and Edge Cases

- Boundary incompleteness: this chunk starts after the first field shifts of `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13` and ends before the final mask for `DCHVM_RIOMMU_STAT0`. A per-file summary must merge adjacent chunks before claiming those registers are complete.
- Generated macro duplication by instance is intentional but high-risk for manual edits. `DP_SYM32_ENC2` and `DP_SYM32_ENC3`, plus `APG2/APG3`, `DME8/DME9`, `VPG8/VPG9`, and `DP_DPHY_SYM320/SYM321`, are structurally parallel; a single copy/paste or generation drift would affect only one hardware instance.
- `_SHIFT` and `_MASK` definitions must remain paired. The visible range has slightly more masks than shifts because the chunk begins after some shifts for the first partial register and ends before one mask for the last partial register.
- Several status/clear fields share registers with control fields, such as APG CRC done clear, APG FIFO overflow clear, metadata DB taken clear, and metadata transmission missed clear. Callers must use read-modify-write discipline appropriate to hardware clear semantics; this header does not encode those semantics.
- Wide masks such as `0xFFFFFFFFL`, `0xFFFF0000L`, `0xFF000000L`, and `0xF0000000L` depend on unsigned 32-bit MMIO handling by consumers. The `L` suffix alone does not prevent sign or width mistakes if consumed through the wrong type.
- Pending/status fields, such as GSP transmission pending, generic packet update pending, FIFO reset done, CRC done, and DCHVM prefetch done, may require polling and timeouts in driver code. No timeout or ordering information is represented here.
- DPHY test-pattern, symbol override, PRBS, and CRC fields are diagnostic or link-training sensitive. Misprogramming these fields can disrupt DisplayPort link training or stream symbol generation.
- Memory power fields appear across DP stream encoders, APG, DME, VPG, SYM32, and DCHVM. Coordinated power sequencing must come from external code.

## Unresolved Cross-Chunk References

- Previous chunk needed: the register comment and earlier shifts for `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13` occur before line 51951. This chunk only contains later shifts and all masks for that register.
- Previous chunks likely contain the earlier `DP_SYM32_ENC1` address-block marker and the complete `GSP_CONTROL0`-`GSP_CONTROL12` sequence; this chunk only shows the tail of encoder instance 1.
- Next chunk needed: `DCHVM_RIOMMU_STAT0__HOSTVM_PREFETCH_DONE_MASK` appears immediately after line 54369 and is required to complete the visible `DCHVM_RIOMMU_STAT0` field pair.
- Next chunk likely continues into `dc_perfmon_dc_perfmondebugind` beginning with `PERFMON_DEBUG_ID`, which is outside this requested range.
- Semantic validation requires companion offset/address headers and consumer code that uses these generated names; this chunk alone cannot prove register address mapping, access width, polling behavior, clear-on-write behavior, or reset defaults.
