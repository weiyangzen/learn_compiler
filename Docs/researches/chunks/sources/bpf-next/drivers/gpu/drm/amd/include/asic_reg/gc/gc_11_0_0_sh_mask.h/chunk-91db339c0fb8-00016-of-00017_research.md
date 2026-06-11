## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

Partial generated AMD GPU register bitfield-mask header for GC 11.0.0. This chunk contains only `#define` constants, mostly paired as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, used to pack, unpack, and modify MMIO register fields safely in driver code.

Visible address blocks include `gc_hypdec`, `gc_pspdec`, `gc_gfx_imu_gfx_imudec`, `gc_gfx_imu_gfx_imu_pspdec`, and `gccacind`. The chunk begins mid-definition and ends truncated at `#defin`, so file boundaries and include guards are not visible here.

Important symbol groups:
- Clock-gating and soft override controls: `ICG_GL1A_CTRL`, `ICG_CHA_CTRL`, `GUS_ICG_CTRL`, `CGTT_PH_CLK_CTRL0..3`, `GFX_ICG_GL2C_CTRL`, `GFX_ICG_GL2C_CTRL1`, `ICG_LDS_CLK_CTRL`, `ICG_CHC_CLK_CTRL`, `ICG_CHCG_CLK_CTRL`.
- Hypervisor / SR-IOV-facing GC controls: `RLC_GPU_IOV_*`, `RLC_SDMA*_STATUS`, `RLC_SDMA*_BUSY_STATUS`, VF doorbell status/set/clear/mask, scheduler fields, interrupt force/disable/status, scratch, firmware/microcode address/data, semaphores, VM busy state.
- GRBM targeting/remap: `GRBM_GFX_INDEX_SR_*`, `GRBM_GFX_CNTL_SR_*`, `GRBM_SE_REMAP_CNTL`, plus pipe/channel steering registers such as `GL2_PIPE_STEER_0..3`, `GL1_PIPE_STEER`, and `CH_PIPE_STEER`.
- User-visible disable/redundancy configuration: `GC_USER_SHADER_ARRAY_CONFIG`, `GC_USER_PRIM_CONFIG`, `GC_USER_SA_UNIT_DISABLE`, `GC_USER_RB_REDUNDANCY`, `GC_USER_RB_BACKEND_DISABLE`, `GC_USER_RMI_REDUNDANCY`, `CGTS_USER_TCC_DISABLE`, `GC_USER_SHADER_RATE_CONFIG`.
- PSP/security-related controls: CP indexed data-memory access registers, `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, GRBM CAM remap fields, and `RLC_FWL_FIRST_VIOL_ADDR`.
- GFX IMU interface: `GFX_IMU_C2PMSG_0..47`, message flags/access controls, RLC message registers/status, SOC request registers, VF control, telemetry, scratch registers, GTS offsets, interrupt controller mask/level/edge/priority/status, IH metadata, clock/reset/isolation/fence/core-control fields, and timer blocks.
- CAC/performance/power tables: `GC_CAC_ID`, `GC_CAC_CNTL`, many `GC_CAC_ACC_*` accumulator registers, release/stall/power-break LUT definitions, fixed-pattern perf counters, and partial `HW_LUT_UPDATE_STATUS`.

Dependencies are implicit: this header provides masks/shifts only, so users need matching register-address definitions from the GC 11.0.0 register headers and AMDGPU MMIO helper macros/functions elsewhere. No functions, structs, types, or runtime logic are defined in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware-description source. Driver code can combine these masks with register reads/writes to configure clock gating, firmware/RLC/IMU communication, virtualization state, interrupt routing, shader-array/resource disablement, and performance/telemetry counters for AMD GC 11.0.0 hardware.

Risks:
- Incorrect mask/shift values can silently program wrong hardware bits.
- Many fields are full-register `0xFFFFFFFFL`; callers must know whether writes are safe or read-only/status-only.
- Several registers expose debug, secure, VF, firmware, reset, and interrupt controls; misuse can affect isolation, power management, or device liveness.
- Reserved masks are defined but should generally be preserved unless hardware documentation says otherwise.
- Because this is a partial chunk, do not assume include guards, address constants, or adjacent definitions from the full file.

Study notes: treat the file as generated register metadata, not hand-authored logic. When tracing usage, search for the register base names without `__SHIFT`/`_MASK`, then inspect whether callers use read-modify-write helpers that preserve reserved bits. For virtualization and reset paths, pay special attention to `RLC_GPU_IOV_*`, `GFX_IMU_*RESET*`, `GFX_IMU_*INT*`, and PSP debug/CAM fields.
