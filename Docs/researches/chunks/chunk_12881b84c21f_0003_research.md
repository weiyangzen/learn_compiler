# Chunk Research: chunk_12881b84c21f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`  
Line range: 5165-7650

## Scope

This chunk is a generated AMD DCN 3.1.5 register-offset header slice. It contains only C preprocessor `#define` constants: register offset macros named `reg...` and companion `reg..._BASE_IDX` macros. There are no functions, structs, enums, executable statements, or local data objects.

The range contains 2,402 `#define` lines: 1,201 register-offset macros and 1,201 matching `_BASE_IDX` macros. The slice starts inside the prior `dce_dc_dpp2_dispdec_cm_dispdec` block at `regCM2_CM_GAMCOR_RAMB_REGION_10_11_BASE_IDX`, covers the tail of DPP2 color-management offsets, complete DPP2 top/perfmon blocks, a broad DPP3 block set, the beginning and main body of MPC compositor/output-color/RMU blocks, and then enters ABM0 backlight/histogram offsets. It ends at `regABM0_DC_ABM1_HG_RESULT_7`, so the ABM0 histogram result list continues in the next chunk.

## APIs and Macro Surface

The public API surface is the generated macro namespace consumed by AMDGPU display code and register-table initializers. Each hardware register gets two compile-time constants:

- `reg<block>_<register>`: the register offset, such as `regCM3_CM_CONTROL 0x1161` or `regMPC_RMU1_3DLUT_DATA 0x06fb`.
- `reg<block>_<register>_BASE_IDX`: the base-index selector used by AMD register access infrastructure. DPP/DPP-CM/DPP-perfmon definitions in this chunk use base index `2`; MPC and ABM0 definitions use base index `3`.

Address-block comments visible in the chunk define the generated grouping:

- Lines 5165-5483 continue `dce_dc_dpp2_dispdec_cm_dispdec` from the preceding chunk, covering the tail of `CM2` gamma-correction RAMB regions, blend gamma (`BLNDGAM`) LUT/RAMA/RAMB controls, HDR multiplier, CM memory power control/status, dealpha, coefficient format, shaper LUT/RAMA/RAMB controls, 3D LUT access/output normalization, and test-debug offsets.
- `dce_dc_dpp2_dispdec_dpp_top_dispdec` at lines 5484-5497 defines `DPP_TOP2` top-level DPP control, required space, debug, counter, and host read control offsets.
- `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` at lines 5500-5519 defines `DC_PERFMON13` counter control/state/current/high/low offsets.
- `dce_dc_dpp3_dispdec_cnvc_cfg_dispdec`, `cnvc_cur`, `dscl`, `cm`, `dpp_top`, and DPP perfmon blocks at lines 5522-6211 define DPP3 conversion, cursor, scaler, color-management, top-level, and `DC_PERFMON14` offsets.
- `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc3_dispdec` at lines 6214-6339 define four MPCC compositor instances. Each instance exposes top/bottom selection, OPP id, control, alpha multiplier, background color, top/bottom gain, memory power control, mux status, idle/busy/disabled/data-error status, and status offsets.
- `dce_dc_mpc_mpc_cfg_dispdec` at lines 6342-6411 defines global MPC clock/reset/control/debug/CRC/GSL/out-mux/DWB-mux offsets.
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec` at lines 6414-6433 defines `DC_PERFMON15` offsets.
- `dce_dc_mpc_mpcc_ogam0_dispdec` through `dce_dc_mpc_mpcc_ogam3_dispdec` at lines 6436-7153 define four repeated MPCC output-gamma/gamut-remap instances. Each instance includes OGAM mode/LUT access, RAMA/RAMB piecewise-region controls, and MPC gamut-remap matrix coefficient offsets.
- `dce_dc_mpc_mpc_ocsc_dispdec` at lines 7156-7299 defines MPC output muxes, output denormalization controls for outputs 0-3, output CSC coefficient format/mode, A/B bank CSC coefficient registers, and OCSC test/debug offsets.
- `dce_dc_mpc_mpc_rmu_dispdec` at lines 7302-7563 defines RMU control/memory power plus RMU0 and RMU1 shaper and 3D LUT programming offsets.
- `dce_dc_opp_abm0_dispdec` starts at lines 7566-7650 and defines ABM0 PWM/backlight level controls, ABM1 adaptive contrast/histogram/luma-stat controls, histogram bin shift indexes, and the first seven histogram result offsets.

## Control Flow

There is no runtime control flow in this header chunk. Its effective flow is declarative and follows generated hardware register address ordering. Downstream control flow is created when AMDGPU display code selects this ASIC header and passes the macros through register read/write/update helpers.

The ordering still matters as hardware documentation:

- The DPP2 tail finishes a color-management programming sequence: gamma correction RAMB region descriptors are followed by blend gamma setup, CM memory power controls, shaper LUT setup, and 3D LUT access/output normalization. Driver color-management paths need these offsets as a coherent bank even though this chunk starts mid-bank.
- DPP3 is laid out in pipeline order: CNVC surface format and color-key/alpha controls, cursor controls, scaler taps/viewport/recout/filter controls, CM gamma/shaper/3D LUT controls, top-level DPP control, and perfmon counters.
- MPC compositor blocks are emitted as repeated MPCC instances, followed by global MPC configuration, perfmon, output gamma, output CSC, and RMU. This mirrors how composition state is assembled: per-plane MPCC state feeds global output routing, gamma/CSC/color remap, and RMU LUT processing.
- ABM0 starts with backlight PWM target/current/final/minimum duty-cycle controls and then ABM1 contrast/histogram/luma-stat registers. The chunk ends while enumerating histogram result registers, so result-consumption code needs following offsets from the next chunk.

## State and Data Semantics

The macros describe hardware-visible MMIO register locations, not C-managed state. The underlying state categories visible in this chunk are:

- DPP2/DPP3 color-management state: gamma correction, blend gamma, shaper LUTs, 3D LUTs, gamut remap, HDR multiplier, dealpha, coefficient format, bias/scale controls, and CM memory power status.
- DPP3 pixel conversion and cursor state: surface pixel format, alpha/keying controls, realpha, cursor control/position/hot spot/scale-bias state.
- DPP3 scaler state: scaler coefficient RAM selection/tap data, viewport sizing/start, recout and manual recout controls, scale ratios, initial phase, filter controls, mode, debug, power, and memory power control.
- DPP top/performance state: DPP control/debug/counter/host-read registers and `DC_PERFMON13`/`DC_PERFMON14` counter state/value registers.
- MPCC composition state: per-instance top/bottom source selection, OPP routing, alpha multiplication, background color, gain, memory power, mux status, and status flags.
- MPC global state: clock gating, soft reset, CRC selection/results, GSL controls, output muxing, and DWB muxing.
- MPCC OGAM and gamut state: output gamma LUT index/data/control, RAMA/RAMB segmented region programming, gamut-remap matrix mode/format and A/B coefficient banks for MPCC OGAM0-3.
- MPC output CSC state: output muxes, denormalization, output CSC coefficient format, per-output CSC mode, and A/B coefficient banks for outputs 0-3.
- RMU color-processing state: RMU mux/memory controls, two RMU shaper LUTs with RAMA/RAMB segmented regions, and RMU0/RMU1 3D LUT mode/index/data/read-write/output-normalization/output-offset registers.
- ABM0 backlight/adaptive brightness state: BL1 PWM ambient/user/target/current/final/minimum duty-cycle values, ABM control/update/lock registers, ABM1 ACE slope/threshold/misc controls, luma statistics, sample rates, histogram bin shift indexes, and early histogram result registers.

The numeric offset values are hardware ABI. Names repeat across instances with different offsets: for example MPCC0-3 use `0x0000`, `0x0020`, `0x0040`, and `0x0060` ranges, while MPCC_OGAM0-3 use `0x0100`, `0x0180`, `0x0200`, and `0x0280` ranges. Consumers must preserve both the instance suffix and base index when selecting registers.

## Dependencies

This header depends on the generated AMD display register model used under `drivers/gpu/drm/amd/include/asic_reg`. It is not meaningful as a standalone API; it is selected alongside matching DCN 3.1.5 shift/mask headers and AMDGPU display register-access helpers.

Primary dependencies visible from the chunk are:

- Matching field-definition headers, especially `dcn_3_1_5_sh_mask.h`, for bit positions and masks corresponding to these offsets.
- AMDGPU display code that constructs register tables for DPP, MPCC/MPC, OPP/ABM, color management, scaler, perfmon, and backlight features.
- Generated address-block metadata encoded in comments such as `dce_dc_dpp3_dispdec_cm_dispdec`, `dce_dc_mpc_mpc_rmu_dispdec`, and `dce_dc_opp_abm0_dispdec`.
- Hardware instance conventions: DPP2/DPP3 and `DC_PERFMON13/14` use base index `2`, while MPC, MPCC, RMU, and ABM0 use base index `3`.
- Adjacent chunks for complete logical register banks, since this range begins inside a DPP2 CM block and ends inside an ABM0 histogram block.

## Risks and Edge Cases

- The chunk starts with only `_BASE_IDX` for `regCM2_CM_GAMCOR_RAMB_REGION_10_11`; its offset macro is before line 5165. Tools that expect every offset and base-index pair to be fully contained in the range must account for this boundary split.
- The chunk ends with `regABM0_DC_ABM1_HG_RESULT_7` without the matching `_BASE_IDX` and without later histogram result registers. The following chunk is required to complete ABM0 result offsets.
- The file is generated-style hardware ABI. Manual edits to offset values, base indices, or instance suffixes can silently direct MMIO operations to the wrong block.
- Many blocks are structurally repeated. Copy/paste or table-generation mistakes can compile cleanly while mixing DPP2 vs DPP3, MPCC0-3, OGAM0-3, RMU0/RMU1, or output CSC0-3 offsets.
- Base index changes are semantic. Reusing a register offset with the wrong `_BASE_IDX` can access an unintended register aperture even if the numeric offset looks correct.
- Color pipelines have paired RAMA/RAMB tables and A/B coefficient banks. Treating one bank as complete, or deduplicating similar names, can break double-buffered LUT or matrix programming.
- Sparse offsets are present. For example `CM2_CM_MEM_PWR_STATUS` jumps from `0x10a8` to `0x10a9`, then `CM2_CM_DEALPHA` is `0x10ab`; ABM0 jumps from `0x0e8c` to `0x0e8e`. Consumers should not infer every intermediate offset exists.
- Perfmon IDs are instance-specific: `DC_PERFMON13` and `14` are DPP perfmons, while `DC_PERFMON15` belongs to the MPC perfmon block. Shared helper code must preserve the owning block when mapping counters.

## Unresolved Cross-Chunk References

- The preceding chunk is required for the beginning of `dce_dc_dpp2_dispdec_cm_dispdec`, including the offset for `regCM2_CM_GAMCOR_RAMB_REGION_10_11` and earlier CM2 gamma-correction state.
- The next chunk is required to finish `dce_dc_opp_abm0_dispdec`, beginning with the `_BASE_IDX` for `regABM0_DC_ABM1_HG_RESULT_7` and continuing the rest of ABM0 histogram/backlight registers.
- Runtime users of these macros are outside this header slice. The merged research should connect these offsets to AMDGPU DC register table construction, color-management programming, scaler setup, MPC/MPCC composition, RMU programming, perfmon access, and ABM/backlight control paths.
- Matching shift/mask definitions are not in this file. Field semantics such as bit widths, enable bits, and status meanings require the sibling `*_sh_mask.h` chunks.
- Sibling DCN version headers are needed to determine whether any offset layout here is unique to DCN 3.1.5 or inherited from nearby DCN 3.1.x/DCN 3.2.x register maps.
