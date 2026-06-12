# Chunk Research: chunk_066fc06e99cb_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 37556-40059

## Scope

This chunk is a generated-style AMD GC 12.0.0 register bitfield header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, runtime branches, include directives, or include-guard boundaries are visible in this range.

The range defines 2,166 `#define` entries. The exported macro API follows the standard AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these field definitions with matching register address macros from `gc_12_0_0_offset.h`.

## APIs And Data Defined

The chunk starts mid-register with remaining masks for `GFX_ICG_SX_CLK_CTRL1`, then defines full or mostly-full field maps for several hardware register groups:

- Graphics clock-gating override controls: `GFX_ICG_SX_CLK_CTRL2/3/4`, `GFX_ICG_TA_CTRL`, `GFX_ICG_TD_CTRL`, `DB_CGTT_CLK_CTRL_0`, `GFX_ICG_CB_CTRL`, `GFX_ICG_RMI_CTRL`, `GFX_ICG_SE_CAC_CLK_CTRL`, `CGTT_PH_CLK_CTRL0` through `3`, `GFX_ICG_TCP_CTRL`, `ICG_LDS_CLK_CTRL`, `GFX_ICG_UTCL1_CTRL`, and `GFX_ICG_GRBMH_CTRL`.
- Screen control and per-block clock controls under `gc_gfx_se_gfx_sc_pwrdec`: `CGTT_SC_CLK_CTRL0` through `4`, covering delay/hysteresis fields and many SC/PBB/DB/PA interface clock and stall override bits.
- GL1 clock, MGCG, and steering controls under `gc_gfx_se_gfx_se_gl1_pwrdec` and `gc_gfx_se_gfx_se_hypdec`: `ICG_GL1C_CLK_CTRL`, `GL1I_GL1R_MGCG_OVERRIDE`, `GL1XI_GL1XR_MGCG_OVERRIDE`, `ICG_GL1XC_CLK_CTRL`, `ICG_GL1A_CTRL`, `ICG_GL1XA_CTRL`, `GL1_PIPE_STEER`, and `GL1X_PIPE_STEER`.
- User-visible harvest, redundancy, and shader-rate controls: `GC_USER_SHADER_ARRAY_CONFIG`, `GRBMH_GC_USER_SA_UNIT_DISABLE`, `GC_USER_SA_UNIT_DISABLE_1`, `GC_USER_RB_BACKEND_DISABLE`, `GC_USER_RMI_REDUNDANCY`, `GC_USER_SHADER_RATE_CONFIG`, and `GC_USER_SHADER_RATE_CONFIG_1`.
- GRBMH remap controls: `GRBMH_WGP_SA0_REMAP_CNTL`, `GRBMH_WGP_SA1_REMAP_CNTL`, `GRBMH_RB_SA0_REMAP_CNTL`, `GRBMH_RB_SA1_REMAP_CNTL`, and `GRBMH_GRBM_SA_REMAP_CNTL`. These define WGP-side, shader-array, render-backend, and shader-engine remap enable and target fields.
- Security and CAC/power-monitoring registers: `UTCL1_SECURITY`, `GC_CAC_ID`, `GC_CAC_CNTL`, and accumulator registers for CP, EA, UTCL2 router/VML/walker, GE, PMM, SDMA, CHC, RLC, GRBM, and GL2C blocks. Most accumulator registers expose a full-width `ACCUMULATOR_31_0` field.
- CAC and power-break lookup/status registers: `EDC_STALL_TO_RELEASE_LUT_*`, `PCC_STALL_TO_RELEASE_LUT_*`, `STALL_TO_PWRBRK_LUT_*`, `PWRBRK_STALL_TO_RELEASE_LUT_*`, `PWRBRK_RELEASE_TO_STALL_LUT_*`, `FIXED_PATTERN_PERF_COUNTER_1` through `10`, and `HW_LUT_UPDATE_STATUS_1/2`.
- RTAVFS indirect-register fields under `rtavfs_rtavfs_ind_reg_blk`: `RTAVFS_REG0` through the beginning of `RTAVFS_REG189`. These include zone start/stop counts, zone enable masks, VF frequency/voltage-code pairs, guardbands, CPO average dividers, FSM timing counters, PI/voltage regulator controls, PSM controls, CPO start/stop counters, CPO enable masks, average divider controls, zone/error status, ripple counters for CPO0 through CPO63, frequency-counter overrides, debug-bus controls, and the first visible voltage-code result field in `RTAVFS_REG189`.

## Control Flow

There is no runtime control flow in this chunk. It is declarative register metadata consumed by driver code at compile time.

The typical consuming flow is:

1. A GC 12.0.0 implementation file includes `gc_12_0_0_offset.h` for MMIO register addresses and this `gc_12_0_0_sh_mask.h` header for field layouts.
2. Driver code builds or decodes 32-bit register values with helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or direct mask/shift expressions.
3. The computed values are written to, or read from, hardware registers via AMDGPU/KFD register access paths.

Within this chunk, the visible constants mostly describe low-level control surfaces for clock gating, stall and power-break sequencing, shader-array harvesting/remapping, cache/UTCL security, CAC accounting, and RTAVFS voltage/frequency adaptation. The actual sequencing policy is outside the chunk.

## State And Data Effects

The header itself has no mutable state and performs no reads or writes. Its constants describe mutable GPU hardware state:

- `GFX_ICG_*`, `CGTT_*`, and `ICG_*` fields can force or disable clock-gating behavior for graphics blocks and interfaces.
- `GRBMH_*REMAP*`, `GC_USER_*DISABLE*`, and related fields describe harvested/disabled units, redundancy controls, and logical remapping of WGPs, shader arrays, render backends, and shader engines.
- `UTCL1_SECURITY` exposes an identity-mode enable bit and reserved upper bits.
- `GC_CAC_*` and fixed perf counter fields expose accounting and threshold data used for CAC/power telemetry.
- LUT fields encode hardware transition patterns for EDC/PCC stall-to-release, stall-to-power-break, and power-break release/stall flows; update-status registers expose done/error/error-step fields.
- `RTAVFS_REG*` fields describe AVFS control and observation state, including zone tables, CPO counters, PI gains/limits, voltage regulator controls, PSM measurements, debug-bus selection, and ripple-counter readbacks.

The important invariant is numeric fidelity. If any mask or shift is wrong, consumers can compile successfully while programming or decoding the wrong hardware bitfield.

## Dependencies

- Direct GC 12.0.0 header consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `soc24.c`, `mes_v12_0.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, `imu_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, and KFD files `kfd_mqd_manager_v12.c` and `kfd_device_queue_manager_v12.c`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h` supplies the matching register addresses. This chunk only supplies field shifts and masks, so absolute register locations cannot be derived from it alone.
- Common AMDGPU/KFD register helpers depend on the exact token spelling of `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Renaming a macro is an API break even if the numeric value is unchanged.
- The register families are ASIC-specific. Similar names exist in other `gc_*_sh_mask.h` headers, but adjacent generations may have different field counts or bit positions. For example, this chunk's GC 12.0.0 WGP remap fields expose WGP0-WGP7 per side, while another generation may expose a different number of WGP slots.

## Risks And Invariants

- This file is generated hardware-contract data. Manual edits risk divergence from the authoritative register database and from the matching offset header.
- Reserved fields must remain preserved by consumers doing read/modify/write operations. Several registers expose large `RESERVED` masks, especially in RTAVFS and clock-control areas.
- Full-width fields such as `ACCUMULATOR_31_0`, `PERF_COUNTER`, and many zone enable masks should not be treated as narrow bitfields.
- Repeated register families must stay aligned by instance number. Examples include `CGTT_SC_CLK_CTRL0` through `4`, `GC_CAC_ACC_*` accumulators, `FIXED_PATTERN_PERF_COUNTER_1` through `10`, `RTAVFS_REG54` through `117` CPO start/stop counters, and `RTAVFS_REG122` through `185` CPO ripple counters.
- Clock-gating and stall override bits are high-risk in consumers because setting a wrong bit can alter power/performance behavior or mask a hardware clock/stall path unexpectedly.
- Remap and harvest fields are high-risk because they affect logical routing of GPU units; incorrect masks could expose disabled units or route work to the wrong WGP/RB/SA target.
- RTAVFS fields are high-risk because voltage/frequency adaptation, PI loop parameters, and override selectors can affect stability and power management if programmed incorrectly.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the heading and shift definitions for `GFX_ICG_SX_CLK_CTRL1`; this chunk begins at its `DBG_EN`, reserved, `SX_SX_IO_SOFT_OVERRIDE`, and `BDS_SOFT_OVERRIDE` masks.
- Lines before this chunk also contain earlier graphics clock-control blocks such as `ICG_SP_CLK_CTRL` and `GFX_ICG_SX_CLK_CTRL0`; this chunk continues that larger clock-gating section.
- Lines after this chunk complete `RTAVFS_REG189` with the remaining masks for `RTAVFSVOLTCODEFROMBINARYSEARCH`, `RTAVFSVDDREGON`, `RTAVFSVDDABOVEVDDRET`, and `RESERVED`, then continue into `RTAVFS_REG190` and later RTAVFS controls.
- The full RTAVFS block is not complete in this range. `RTAVFS_REG0` through part of `RTAVFS_REG189` are visible here, but later AVFS control/status registers are outside the chunk.
- The matching offset/base-index definitions are outside this source file in `gc_12_0_0_offset.h`; this chunk cannot identify MMIO addresses or index spaces by itself.
- Actual programming and validation paths for the visible macros live in AMDGPU/KFD implementation files and common register helper macros outside this chunk.
