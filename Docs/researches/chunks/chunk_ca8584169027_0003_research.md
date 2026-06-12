# Chunk Research: chunk_ca8584169027_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`  
Line range: 5208-7706

## Scope

This chunk is a generated AMD DCN 3.1.6 register-offset header slice. It contains preprocessor constants only: `reg...` register offset macros and companion `reg..._BASE_IDX` macros. There are no functions, structs, enums, local variables, executable statements, or control-flow constructs.

The requested range contains 2,399 `#define` lines. The line range starts inside the existing DPP1 color-management block with the `_BASE_IDX` for `regCM1_CM_SHAPER_RAMB_REGION_16_17`, continues through the tail of DPP1 CM, covers complete DPP2 and DPP3 display-pipe register groups, defines MPC/MPCC composition and output-gamma groups, and ends at `regMPC_OUT2_CSC_MODE_BASE_IDX` inside the MPC output color-space conversion block.

## APIs and Macro Surface

The API surface is the generated macro namespace consumed by AMDGPU display register tables and MMIO helper code. Each complete register in the range normally has two compile-time constants:

- `reg<block>_<register>`: the register offset value, such as `regCNVC_CFG2_FORMAT_CONTROL 0x0fa6`, `regCM3_CM_3DLUT_DATA 0x11d4`, or `regMPC_OUT1_CSC_MODE 0x05ae`.
- `reg<block>_<register>_BASE_IDX`: the base-index selector for the AMD register-access aperture. DPP/DPP-CM/DPP-perfmon groups in this chunk use base index `2`; MPC/MPCC groups use base index `3`.

Visible address-block groups are:

- Lines 5208-5250: tail of `dce_dc_dpp1_dispdec_cm_dispdec`, including late `CM1` shaper RAMB region descriptors, CM memory power/status, 3D LUT programming, 3D LUT output normalization/offsets, and CM test-debug index/data.
- Lines 5253-5268: `dce_dc_dpp1_dispdec_dpp_top_dispdec`, defining `DPP_TOP1` control, soft reset, CRC values/control, and host read control.
- Lines 5269-5290: `dce_dc_dpp1_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON12` counter control, state, current value, high, and low registers.
- Lines 5291-5356: `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`, defining `CNVC_CFG2` surface pixel format, format control, FP bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrix banks, coefficient format, pre-degamma, and pre-realpha offsets.
- Lines 5357-5368: `dce_dc_dpp2_dispdec_cnvc_cur_dispdec`, defining `CNVC_CUR2` cursor control, cursor palette colors, and FP scale/bias.
- Lines 5369-5440: `dce_dc_dpp2_dispdec_dscl_dispdec`, defining `DSCL2` scaler coefficient RAM, mode/tap/control, luma/chroma scale ratios and initial phases, black color, update, viewport/recout/manual recout, debug, coefficient RAM conflict, mode status, and memory power offsets.
- Lines 5441-5944: `dce_dc_dpp2_dispdec_cm_dispdec`, defining a full `CM2` color-management register family: degamma/gamma correction, gamut remap, alpha/gamut coefficients, blend gamma, HDR multiplier, memory power, dealpha, shaper LUT/RAMA/RAMB, 3D LUT, output normalization/offset, and test debug.
- Lines 5945-5960: `dce_dc_dpp2_dispdec_dpp_top_dispdec`, defining `DPP_TOP2` control/reset/CRC/host-read offsets.
- Lines 5961-5982: `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON13` offsets.
- Lines 5983-6048: `dce_dc_dpp3_dispdec_cnvc_cfg_dispdec`, defining the `CNVC_CFG3` equivalent of DPP2 pixel conversion, keying, alpha, and pre-CSC controls.
- Lines 6049-6060: `dce_dc_dpp3_dispdec_cnvc_cur_dispdec`, defining `CNVC_CUR3` cursor control/color/FP scale-bias offsets.
- Lines 6061-6132: `dce_dc_dpp3_dispdec_dscl_dispdec`, defining the `DSCL3` scaler equivalent of DPP2 scaler registers.
- Lines 6133-6636: `dce_dc_dpp3_dispdec_cm_dispdec`, defining the `CM3` color-management equivalent of the DPP2 CM block.
- Lines 6637-6652: `dce_dc_dpp3_dispdec_dpp_top_dispdec`, defining `DPP_TOP3` control/reset/CRC/host-read offsets.
- Lines 6653-6674: `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON14` offsets.
- Lines 6675-6802: `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc3_dispdec`, defining four MPCC compositor instances with top/bottom selection, OPP id, control, alpha, background color, gains, memory power, mux status, and status/error registers.
- Lines 6803-6874: `dce_dc_mpc_mpc_cfg_dispdec`, defining global MPC clock gating, soft reset, control, out-mux, output controls, debug, CRC, GSL, clock control, and DWB mux offsets.
- Lines 6875-6896: `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON15` offsets.
- Lines 6897-7616: `dce_dc_mpc_mpcc_ogam0_dispdec` through `dce_dc_mpc_mpcc_ogam3_dispdec`, defining four MPCC output-gamma/gamut-remap instances with OGAM LUT/index/data controls, RAMA/RAMB piecewise region descriptors, memory power, gamut remap mode/format, and A/B coefficient banks.
- Lines 7617-7706: start of `dce_dc_mpc_mpc_ocsc_dispdec`, defining MPC output muxes, output denormalization controls for outputs 0-3, shared output CSC coefficient format, and CSC mode/coefficient A/B banks for outputs 0 and 1, ending at the `MPC_OUT2_CSC_MODE` pair.

## Control Flow

There is no runtime control flow in this chunk. Inclusion is controlled by the header guard at file scope outside this range, and the contents are a declarative list of generated hardware-register constants.

The generated ordering still conveys hardware programming structure:

- The chunk begins by finishing a DPP1 CM programming area: shaper RAMB region descriptors are followed by memory power, 3D LUT access, 3D LUT output adjustment, and test-debug registers.
- DPP2 and DPP3 are emitted in display-pipe order: pixel conversion (`CNVC_CFG`), cursor (`CNVC_CUR`), scaler (`DSCL`), color management (`CM`), top-level DPP control, and DPP-local perfmon.
- MPC content is emitted after the DPP blocks: per-MPCC composition instances, global MPC configuration/perfmon, per-MPCC output gamma and gamut remap, then output color-space conversion.
- Repeated hardware instances use regular suffixes and offset strides. DPP2 and DPP3 duplicate most CNVC/DSCL/CM/DPP_TOP/perfmon names with different instance numbers and offset ranges. MPCC0-3 and MPCC_OGAM0-3 similarly repeat with different base offsets.

Downstream AMDGPU code supplies the actual control flow when it selects this ASIC register map, builds register tables, and passes these macros into register read/write/update helpers.

## State and Data Semantics

The macros describe hardware-visible MMIO register locations rather than C-owned state. State categories visible in this slice include:

- DPP1 late color-management state: shaper RAMB piecewise regions, CM memory power/status, 3D LUT mode/index/data/read-write control, normalized output factors/offsets, and debug selection/data.
- DPP2/DPP3 pixel conversion state: surface format, format control, floating-point bias/scale, color keyer and alpha controls, pre-dealpha/pre-realpha/pre-degamma, pre-CSC matrix banks, and coefficient format.
- DPP2/DPP3 cursor state: cursor control, cursor color entries, and cursor FP scale/bias.
- DPP2/DPP3 scaler state: coefficient RAM selection/data, scaler mode and tap control, luma/chroma horizontal and vertical ratios, initial phase values, black color, update controls, viewport dimensions and starts, recout/manual recout, debug status, conflict status, and memory power.
- DPP2/DPP3 CM state: degamma and gamma correction LUTs, gamut remap matrices, alpha/gamut coefficient banks, blend gamma LUT/RAMA/RAMB regions, HDR multiplier, memory power, dealpha, shaper LUT/RAMA/RAMB regions, 3D LUT access/data/output normalization, and debug registers.
- DPP top and perfmon state: per-DPP control/reset/CRC/host-read registers plus `DC_PERFMON12`, `DC_PERFMON13`, and `DC_PERFMON14` counter controls, state, and values.
- MPCC composition state: source muxing, OPP routing, alpha multiplication, background color, top/bottom gain, memory power, mux status, idle/busy/disabled status, and data-error flags for MPCC0-3.
- MPC global state: clock gating, soft reset, MPC control, output mux and output controls, debug controls/data, CRC result/selection, GSL controls, clock controls, and DWB muxing.
- MPCC OGAM/gamut state: per-instance output gamma LUT controls/data, RAMA/RAMB piecewise region programming, memory power, gamut remap mode/format, and A/B matrix coefficient banks.
- MPC OCSC state visible before the chunk boundary: output muxes 0-3, denormalization clamps for outputs 0-3, shared output CSC coefficient format, and output CSC mode/coefficient banks for outputs 0 and 1 plus the mode register for output 2.

The numeric offsets and base indices form a hardware ABI. Similar names across instances are not interchangeable: for example `CM2` and `CM3` describe separate DPP pipes, `DC_PERFMON12` through `DC_PERFMON15` belong to different blocks, and MPCC/OGAM instances use distinct offset ranges under base index `3`.

## Dependencies

This header slice depends on the generated AMD display register model under `drivers/gpu/drm/amd/include/asic_reg`. It is intended to be included with matching DCN 3.1.6 register field definitions and AMDGPU display register-access infrastructure.

Visible and implied dependencies include:

- Matching field shift/mask definitions, especially the sibling DCN 3.1.6 `*_sh_mask.h` header, for the bit layout of each offset defined here.
- AMDGPU DC register-table construction for DPP, CNVC, cursor, DSCL, CM, DPP top, DPP perfmon, MPC, MPCC, MPCC OGAM, gamut remap, and output CSC blocks.
- Register access helpers that combine a `reg...` offset with its `reg..._BASE_IDX` selector.
- Hardware instance conventions encoded by generated comments such as `dce_dc_dpp2_dispdec_cm_dispdec`, `dce_dc_mpc_mpcc_ogam3_dispdec`, and `dce_dc_mpc_mpc_ocsc_dispdec`.
- Adjacent chunks of this same oversized header, because the requested range begins inside a logical DPP1 CM block and ends inside a logical MPC OCSC block.

## Risks and Edge Cases

- The first line in the requested range is only `regCM1_CM_SHAPER_RAMB_REGION_16_17_BASE_IDX`; the corresponding offset macro is at line 5207, outside this chunk. Pair-based tooling must tolerate the split.
- The chunk ends after `regMPC_OUT2_CSC_MODE_BASE_IDX`. The output-2 CSC coefficient registers, output-3 CSC registers, and any later OCSC debug/test registers are outside this range.
- The file is generated hardware ABI. Manual changes to offsets, instance suffixes, or base indices can compile cleanly while redirecting MMIO access to the wrong register.
- Repeated block shapes increase copy/paste and table-generation risk. DPP2 vs DPP3, CM2 vs CM3, MPCC0-3, OGAM0-3, and output CSC0-3 all use very similar macro names with different offsets.
- Base index `2` vs `3` is semantically significant. Reusing an offset with the wrong `_BASE_IDX` can target the wrong register aperture even if the register name looks correct.
- Many color paths use double-buffered or paired data banks: RAMA/RAMB LUT regions, A/B CSC coefficient banks, and per-channel R/G/B offsets. Deduplicating or partially copying these macros can break color programming.
- Sparse offset ranges are normal. Consumers should not infer that every numeric address between two visible offsets is a valid register.
- Perfmon numbering is block-specific. `DC_PERFMON12`, `13`, and `14` are tied to DPP1/DPP2/DPP3 in this chunk, while `DC_PERFMON15` belongs to MPC.

## Unresolved Cross-Chunk References

- The preceding chunk is required for the start of the DPP1 CM block, including `regCM1_CM_SHAPER_RAMB_REGION_16_17` at line 5207 and earlier shaper/gamma/color-management offsets.
- The following chunk is required to complete `dce_dc_mpc_mpc_ocsc_dispdec`, beginning after `regMPC_OUT2_CSC_MODE_BASE_IDX` with output-2 CSC coefficients and later OCSC definitions.
- Matching shift/mask chunks are required to explain bit fields, enable bits, status bits, and coefficient encoding for these offsets.
- Runtime users are outside this header slice. The merged per-file research should connect these macros to AMDGPU DC register table macros, color-management programming, scaler setup, MPCC/MPC composition, perfmon access, and output CSC programming.
- Neighboring DCN version headers are needed to determine which offsets are specific to DCN 3.1.6 versus shared with nearby DCN 3.1.x register maps.
