# Chunk Research: chunk_0e824b5ddbf6_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`
Line range: 10762-13318

## Scope

This chunk is a generated AMD DCN 4.2.0 register-offset header slice. It contains no executable C, no structs, no enums, and no functions. Its API surface is a flat C preprocessor namespace of register offset macros and paired `_BASE_IDX` macros used by DCN42 display code to build MMIO register-address tables.

The requested range starts one line after `regDIG1_DIG_FE_CNTL` in the prior `dce_dc_dio_dig1_dispdec` block. The first visible line is therefore the dangling pair member `regDIG1_DIG_FE_CNTL_BASE_IDX`. The range ends inside `dce_dc_hpo_dp_dphy_sym320_dispdec` after `regDP_DPHY_SYM320_DP_DPHY_SYM32_TP_PRBS_SEED0`, before that register's `_BASE_IDX` partner and the remaining DPHY test-pattern registers.

Within the visible range there are 2,386 `#define reg...` lines: 1,193 register offset macros and 1,193 `_BASE_IDX` macros. All visible `_BASE_IDX` values are `2`.

## APIs And Data Contracts

- Register offset macros use the form `#define reg<block/register> 0x...`.
- Register base-index macros use the form `#define reg<block/register>_BASE_IDX 2`.
- Consumer macros combine both pieces, typically as `BASE(reg..._BASE_IDX) + reg...`, where `BASE()` resolves `ctx->dcn_reg_offsets[seg]` for DCN42.
- Address-block comments provide generated hardware grouping metadata, such as `// addressBlock: dce_dc_dio_dp1_dispdec` and `// base address: 0x490`. These comments are useful for provenance and grouping, but the exported compile-time API remains the macro namespace.
- Offset values are explicit generated constants. Repeated instance families look regular, but the chunk includes gaps, omitted addresses, and per-family spacing; consumers should not derive offsets by arithmetic unless a generated table explicitly does so.

## Visible Register Groups

- Lines 10762-10870: continuation of `dce_dc_dio_dig1_dispdec` from the previous chunk.
  - Contains the base-index for `DIG_FE_CNTL` plus the rest of the DIG1 encoder front-end/backend block.
  - Includes DIG front-end clock/enable controls, output CRC controls/results, test/random/clock patterns, FIFO controls, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, HDMI deep-color/audio clock regeneration registers, DIG audio/backend controls, TMDS controls, TMDS sync/control character registers, and `DIG_VERSION`.
- Lines 10871-11060: `dce_dc_dio_dp1_dispdec`.
  - Defines DP1 link, pixel format, MSA colorimetry/config/misc, video stream and timing, video M/N, link framing, DPHY training/test/scrambler/CRC, transfer-unit, secondary-data, audio, MST/MSE, MSO, SDP/GSP, ALPM, symbol counter, and panel replay control registers.
- Lines 11061-12153: DIO instances for DIG2 through DIG4 and DP2 through DP4.
  - `VPG2`/`VPG3`/`VPG4` expose generic packet, GSP update/immediate controls, status, memory power, and ISRC access/data registers.
  - `APG2`/`APG3` expose audio packet, AZ endpoint, channel status, infoframe, generic packet, sample, memory power, and speaker allocation registers. `APG4` in this range is much smaller, only audio packet/sample control and memory power.
  - `DME2`/`DME3`/`DME4` expose DME control and memory control pairs.
  - `DIG2`/`DIG3`/`DIG4` mirror the DIG1 HDMI/TMDS/DIG front-end/backend register pattern.
  - `DP2`/`DP3`/`DP4` mirror the DP1 link/video/DPHY/secondary-data/audio/MST/MSO/ALPM/symbol-counter/panel-replay pattern.
- Lines 12154-12795: DSC instances 0 through 3.
  - Each instance has `DSC_TOPn` clock-gating, debug, memory power, force, and scratch registers.
  - Each instance has one `DSCCIFn_DSCCIF_CONFIG0` register.
  - Each instance has a large `DSCCn` compressor-control block covering slice dimensions, picture dimensions, chunk size, RC parameters, PPS identifiers and payload words, output stream/data interface controls, clock controls, memory power, soft reset, status, debug, watchdog, and related compressor state.
- Lines 12298-12817: DSC performance monitor blocks for instances 0 through 3.
  - Each `dsc_dcperfmon` block defines perfmon control, config, counter, high counter, test/debug, and max/min threshold pairs.
- Lines 12818-13069: writeback instance 0.
  - `dce_dc_wb0_dispdec_dwb_top_dispdec` defines DWB clock/memory power, update, CRC, output, backpressure, host read, overflow, reset, and debug registers.
  - `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec` defines writeback perfmon control/config/counter/test/debug/threshold registers.
  - `dce_dc_wb0_dispdec_dwbcp_dispdec` defines writeback color-pipeline controls: HDR multiplier, gamut remap coefficients, output gamma LUT controls/data, RAMA/RAMB piecewise start/end/base/slope/offset/region controls, and `DWB_SOURCE_SELECT`.
- Lines 13070-13085: `dce_dc_dchvm_hvm_dispdec`.
  - Exposes DCHVM control, clock, memory, RIOMMU control, and RIOMMU status registers.
- Lines 13086-13318: HPO DisplayPort stream/link/DPHY encoder 0.
  - `dce_dc_hpo_dp_stream_enc0_dispdec` defines stream clock, control/status, software reset, and memory power.
  - HPO APG/DME/VPG sub-blocks define audio packet/sample controls, DME control/memory control, generic packet controls/status/memory power, and ISRC access/data.
  - `dce_dc_hpo_dp_sym32_enc0_dispdec` defines the 32-symbol stream encoder: reset/enable, video FIFO, double-buffer controls, pixel format, MSA words, HBLANK control, SDP/GSP controls, audio SDP controls, metadata packet control, video MSA/VBID/stream/panel replay controls, CRC result/status, symbol counting, ALPM sleep/wake/request/ready/hardware/start/interrupt/status controls, memory power, and spare register.
  - `dce_dc_hpo_dp_link_enc0_dispdec` defines link encoder clock control and spare.
  - `dce_dc_hpo_dp_dphy_sym320_dispdec` begins the 32-symbol DPHY block with control/status, SAT update, VC rate controls, SAT VC registers/statuses, eDP config/ASSR, ALPM sleep/wake/control, test-pattern config, and the first visible PRBS seed register.

## Control Flow

There is no runtime control flow in this header. The effective flow occurs in consumers:

- DCN42 code includes `dcn_4_2_0_offset.h` with the matching `dcn_4_2_0_sh_mask.h`.
- Register-list macros in DCN42 resource code expand names from this header into concrete addresses using `BASE(reg..._BASE_IDX) + reg...`.
- DMUB DCN42 code uses `REG_OFFSET_EXP(reg_name)` with the same base-index pattern.
- Later read/modify/write helpers operate on those assembled addresses and field masks from the paired shift/mask header.

So the chunk contributes compile-time address data. Programming order, polling loops, reset sequences, and error handling are implemented outside this file.

## State Modeled

The chunk models static hardware address state rather than software state:

- DIO encoder and link state for DIG1-DIG4 and DP1-DP4.
- HDMI/TMDS packet, audio, CRC, FIFO, and test-pattern register locations.
- DisplayPort link, video timing/MSA, DPHY training, CRC, secondary-data, MST/MSO, ALPM, symbol counting, and panel replay register locations.
- VPG/APG/DME packet, audio, metadata, and memory-power register locations.
- DSC compressor, DSCIF, DSC top, and DSC performance monitor state for instances 0-3.
- DWB top, writeback perfmon, and writeback color-pipeline state.
- DCHVM and RIOMMU-related register locations.
- HPO DP stream encoder, APG/DME/VPG, Sym32 encoder, link encoder, and DPHY Sym32 register locations.

## Dependencies

- Paired generated field metadata: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`.
- Direct include consumers found in this tree:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- DCN42 resource macros depend on `ctx->dcn_reg_offsets[seg]` and the `_BASE_IDX` values in this header.
- Runtime semantics depend on DCN42 component code under DIO, HPO, DCCG, HUBP, HUBBUB, MMHUBBUB, writeback, IRQ, GPIO, and DMUB modules; this chunk only names the registers.
- The register values depend on AMD's generated ASIC register database. Manual edits risk desynchronizing offsets, base indices, and masks.

## Risks And Edge Cases

- Chunk-boundary risk at the start: `regDIG1_DIG_FE_CNTL_BASE_IDX` is visible without its `regDIG1_DIG_FE_CNTL` offset partner, which is on line 10761 outside this range.
- Chunk-boundary risk at the end: `regDP_DPHY_SYM320_DP_DPHY_SYM32_TP_PRBS_SEED0` is visible without its `_BASE_IDX` partner, which starts on line 13319 outside this range.
- All visible base indices are `2`, but that should not be generalized to the whole file or other DCN versions.
- Generated repeated blocks are similar but not identical. `APG4` is visibly smaller than `APG2` and `APG3` in this slice, and HPO APG/VPG/DME blocks use separate HPO naming.
- Offset gaps are normal in generated register maps. Validators should not treat non-contiguous offsets as missing data without checking the hardware database.
- The flat macro namespace can compile with the wrong DCN generation if include paths are mixed incorrectly, producing silent MMIO misaddressing rather than a type error.
- `_BASE_IDX` values are as important as offsets. A correct `reg...` value with a wrong base segment would resolve to a wrong final address.
- Field-level behavior cannot be inferred from offsets alone; masks and shifts must be checked in the matching `dcn_4_2_0_sh_mask.h`.

## Unresolved Cross-Chunk References

- The `dce_dc_dio_dig1_dispdec` block marker and `regDIG1_DIG_FE_CNTL` offset are immediately before this range.
- The rest of `dce_dc_hpo_dp_dphy_sym320_dispdec`, including `regDP_DPHY_SYM320_DP_DPHY_SYM32_TP_PRBS_SEED0_BASE_IDX` and subsequent PRBS/custom/test-pattern registers, is after this range.
- Earlier chunks are needed for DIG0/DP0, VPG/APG/DME0-1, upstream DIO/DCIO/AUX/HPD context, and any file-level header guard/licensing context.
- Later chunks are needed for remaining HPO DPHY registers, additional HPO instances if present, and the file's closing guard.
- Runtime programming flows for DIO, DSC, DWB, DCHVM, and HPO registers are in DCN42 source files outside this header slice.
