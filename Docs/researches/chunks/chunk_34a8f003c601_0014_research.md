# Chunk Research: chunk_34a8f003c601_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 32613-35148

## Scope

This chunk is a middle slice of the generated GC 11.0.0 shift/mask header. It contains C preprocessor constants for register bitfields: `REGISTER__FIELD__SHIFT` constants and matching `REGISTER__FIELD_MASK` constants.

The range is data-only. It contains no functions, structs, enums, executable statements, or runtime branches. The visible register families cover late graphics/cache performance counter selectors, RLC streaming performance monitor and accumulator controls, RMI/GCR/PA/UTCL1/GUS perf counters, GRTAVFS/RTAVFS access windows, CP hypervisor and microcode/base registers, and a large RLC block for timers, interrupts, clock counts, power gating, doorbells, SERDES, SRM, UTCL1 status/error reporting, pace timers, CP invalidation status, and SPP shader profiling.

The requested range starts inside the `GL2C_PERFCOUNTER1_SELECT` register definition: only its final four mask macros are visible here, while its shift macros are in the previous chunk. The range ends at the comment line `//RLC_SPP_INFLIGHT_RD_ADDR`; the field definitions for that register begin in the next chunk.

## APIs And Data Defined

- The public API surface is a large set of generated `#define` macros with names shaped as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Lines 32613-35148 contain 2,138 `#define` directives: 1,067 shift constants and 1,071 mask constants. The mask-heavy difference is expected because the chunk begins with mask lines from a register started in the previous chunk.
- Shift values are bit positions such as `0x0`, `0xa`, `0x10`, `0x18`, and `0x1f`; mask values are 32-bit field masks, usually with an `L` suffix.
- The macros are the bitfield companion API for register offsets in `gc_11_0_0_offset.h`. Consumers combine an offset macro such as `regRLC_PG_CNTL` with masks such as `RLC_PG_CNTL__GFX_POWER_GATING_ENABLE_MASK` or shift constants such as `RLC_PG_CNTL__SMU_HANDSHAKE_DISABLE__SHIFT`.

Major visible register groups include:

- Performance counter selectors for graphics/cache blocks: `GL2C`, `GL2A`, `GL1C`, `CHC`, `CHCG`, `CB`, `DB`, `RMI`, `GCR`, `PA_PH`, `UTCL1`, `GL1A`, `GL1H`, `CHA`, and `GUS`.
- Repeated perf counter selection fields: `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, and `PERF_MODE*` fields. Most selector fields are 10 bits, while mode fields commonly occupy upper nibbles.
- `CB_PERFCOUNTER_FILTER` fields for filtering color-buffer perf events by operation, format, clear, MRT, sample count, and fragment count.
- RLC SPM setup and ring state: `RLC_SPM_PERFMON_CNTL`, ring base/size/read/write pointers, segment sizing, global/SE mux select address/data registers, and SPM pause/status.
- RLC SPM accumulator state and control: dataram/SWA dataram/ctrlram address and data windows, address offsets, `RLC_SPM_ACCUM_STATUS`, `RLC_SPM_ACCUM_CTRL`, `RLC_SPM_ACCUM_MODE`, thresholds, sample count, write count, and 32-bit counter regions.
- RLC RSPM request/return windows for global and SE paths: request data, request op, return data, return op, command, and command acknowledgement fields.
- GPU IOV perf counter access: `RLC_GPU_IOV_PERF_CNT_CNTL`, write/read address fields including block/index selectors, and read/write data registers.
- GRTAVFS and RTAVFS access blocks: register address, write/read data, register control/status, target frequency/voltage, soft reset, PSM control, and clock control for global and SE variants.
- CP hypervisor/microcode and instruction/data cache base fields: PFP/ME/MEC ucode address/data, ME/MEC RAM access windows, PFP/ME/CPC/MES instruction cache base controls, MES data/instruction bounds, GFX RS64 data-cache bases, and MEC data-cache/MIB/MDB bounds.
- RLC core control and status: `RLC_CNTL`, `RLC_F32_UCODE_VERSION`, `RLC_STAT`, reference-clock timestamps, GPU clock count/capture registers, `RLC_UCODE_CNTL`, and jump-table restore.
- RLC GPM timers and interrupts: timer interval registers 0-4, `RLC_GPM_TIMER_CTRL`, `RLC_GPM_TIMER_STAT`, legacy interrupt status/clear/disable, thread interrupt status/disable/force, and `RLC_INT_STAT`.
- RLC clock and power management: `RLC_MGCG_CTRL`, `RLC_PG_CNTL`, `RLC_PG_DELAY*`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_RAMP_CTRL`, 3D-specific CGCG/CGLS and ramp controls, dynamic/static power-gating status and request masks, max powered-up WGP control, and auto power-gating control.
- RLC doorbell interfaces: `RLC_RLCG_DOORBELL_*` and `RLC_RLCV_DOORBELL_*` range, control, status, and 64-bit data low/high registers for doorbells 0-3.
- RLC SERDES and SRM controls: SERDES read index/data, mask, command/control, data, busy/status fields, SRM control/status, and indexed control address/data windows 0-7.
- RLC UTCL1 controls and error/status registers: GPM thread 0-2 UTCL1 controls, SPM UTCL1 control, status/error registers for SPM and GPM threads, and broader UTCL1 status.
- SPP profiling start: `RLC_SPP_CTRL`, `RLC_SPP_SHADER_PROFILE_EN`, `RLC_SPP_SSF_CAPTURE_EN`, and SSF threshold registers for PS, GS, HS, CSG, and CS profiling.

## Control Flow

There is no runtime control flow in this chunk. All content is preprocessor data.

The indirect consuming flow is:

1. GC 11.0.0 driver code includes `gc_11_0_0_offset.h` and this matching `gc_11_0_0_sh_mask.h`.
2. Code computes a register address using generated offset macros, often through SOC15 register helpers.
3. Code reads a 32-bit register value, masks out a field with `REGISTER__FIELD_MASK`, shifts with `REGISTER__FIELD__SHIFT`, or builds a new field value by shifting then masking.
4. The resulting value controls hardware state such as performance counter muxing, RLC firmware/control state, power gating, clock gating, interrupts, doorbells, or profiling capture.

The chunk therefore affects control flow only indirectly. Incorrect masks or shifts can make otherwise-correct driver logic test or update the wrong bits, causing wrong branch decisions in polling paths, incorrect feature enablement, failed waits, missed interrupts, or unintended hardware configuration.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its macros describe bit layout for 32-bit MMIO registers in the GC 11.0.0 hardware register contract.
- State reached through consumers includes perf counter selection, counter filtering, SPM ring buffers and accumulator state, RLC busy/idle/thread status, GPM timer state, interrupt status and clearing, microcode access windows, CP/MES/MEC cache base and bounds, power-gating and clock-gating controls, doorbell configuration and payload registers, SERDES command/status, SRM indexed access, UTCL1 error/status reporting, CP stat invalidation reporting, SMU clock requests, and SPP shader profiling.
- Many registers use paired control/status semantics visible in the names, such as timer control versus timer status, interrupt status versus clear/disable/force, doorbell control versus status/data, and accumulator control versus status.
- Reserved fields are explicitly represented by masks. Consumers should preserve reserved bits with read-modify-write sequences unless hardware documentation or surrounding code says otherwise.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h` supplies the companion register offset macros for these field masks and shifts.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h` is the matching generated default-value header for this register generation.
- Direct include sites for this header include `amdgpu/gfx_v11_0.c`, `amdgpu/mes_v11_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v11.c`, `amdgpu/gfxhub_v3_0.c`, `amdgpu/sdma_v6_0.c`, `amdgpu/soc21.c`, `amdgpu/imu_v11_0.c`, `amdkfd/kfd_mqd_manager_v11.c`, `amdkfd/kfd_device_queue_manager_v11.c`, `display/amdgpu_dm/amdgpu_dm_plane.c`, and `amdgpu/amdgpu_display.c`.
- Runtime access depends on AMDGPU/SOC15 helper macros and functions such as register offset construction, `RREG32*`, `WREG32*`, and read-modify-write helpers in the surrounding driver code.
- The visible `addressBlock` comments identify generated hardware blocks: `gc_grtavfs_grtavfs_dec`, `gc_grtavfs_se_grtavfs_dec`, `gc_grtavfsdec`, `gc_cphypdec`, and `gc_rlcdec`.
- External hardware documentation or the register generator is the authority for whether each field is read-only, write-one-to-clear, sticky, reserved, or has side effects. This header only provides bit positions and masks.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit error in either a shift or mask can silently corrupt MMIO programming while preserving compilation.
- Macro names are part of the API. Token-pasting and direct references require exact register, field, and suffix spelling.
- Shift/mask pairs must stay synchronized. A correct mask with a stale shift, or the reverse, will pack/unpack the wrong value.
- Reserved fields should not be casually written. Several masks cover large reserved ranges; consumers must preserve or program them according to the hardware contract.
- Repeated perf counter blocks are intentionally regular but not identical. Some counters have only one selector, while others expose packed selector pairs and secondary `SELECT1` registers. Mechanical edits can easily copy a wider field layout onto a narrower register.
- Control/status/clear register families have side-effect risk. For example, interrupt clear fields, timer clear fields, doorbell valid bits, accumulator strobes, and power-gating controls may not behave like ordinary storage bits.
- The RLC power and clock gating fields are high impact. Wrong values in `RLC_PG_CNTL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, or ramp/delay fields can affect GPU power-state transitions and hangs.
- Doorbell range and control fields encode address windows and enable modes. Incorrect masks or shifts can route commands to the wrong queue/interface or leave valid doorbell data unread.
- Generated headers often share register names across ASIC generations with changed layouts. Cross-generation comparisons are useful for review but should not override this file's GC 11.0.0 contract.
- This chunk is not a standalone header. It depends on earlier and later lines for the include guard and for complete register definitions at the boundaries.

## Unresolved Cross-Chunk References

- `GL2C_PERFCOUNTER1_SELECT` starts before line 32613. This chunk contains only its final mask definitions; its comment and shift definitions are in the previous chunk.
- `RLC_SPP_INFLIGHT_RD_ADDR` is introduced by a comment at line 35148, but its `ADDR` shift and mask definitions are in the next chunk.
- The remainder of the SPP profiling block, including inflight read data, profile info, global shader ID, and related fields, is outside this range.
- The include guard opening, license, and earlier GC/graphics register masks are outside this chunk; the closing `#endif` is also outside this chunk.
- Register offsets, default values, and runtime access code are not defined here. They must be resolved from the companion generated headers and consuming AMDGPU/KFD/display source files.
- Field access semantics such as read-only, write-one-to-clear, sticky status, privilege restrictions, and sequencing requirements are not encoded in these macros and require external hardware/register documentation or consuming driver logic.
