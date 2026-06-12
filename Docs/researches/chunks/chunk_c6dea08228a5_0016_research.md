# Chunk Research: chunk_c6dea08228a5_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 37515-39992

## Scope

This chunk is a generated AMD GPU register bitfield header segment. It contains C preprocessor macros for register field shifts and masks only; there are no functions, structs, enums, includes, or executable statements in this line range.

The range starts inside the `RLC_CLK_COUNT_STAT` register definition: its register comment and first shift definitions are just before line 37515, while this chunk contains the tail shifts and all masks. It then continues through a large part of the `gc_rlcdec` register block, covering RLC doorbells, power gating, thread control, FED error status, clock gating, UTCL1, SPP profiling, residency counters, interrupt-router status, XT interrupt vectors, SMU/IMU command registers, and memory sleep control. At line 39288 it enters `// addressBlock: gc_rlcsdec` and defines RLCS decode status/control registers through the beginning of `RLC_RLCS_GCR_DATA_2`. The final register is incomplete: only the two `PHASE_4`/`PHASE_5` shift definitions for `RLC_RLCS_GCR_DATA_2` are visible before the chunk ends.

## APIs And Constants

The exported API is the macro namespace consumed by AMDGPU register access code. Each field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`, the low bit position.
- `<REGISTER>__<FIELD>_MASK`, the already-positioned 32-bit mask.

The first visible definitions complete `RLC_CLK_COUNT_STAT` with status bits for `GFXCLK_VALID`, `REFCLK_VALID`, `REFCLK_RUN_RESYNC`, `REFCLK_RESET_RESYNC`, `REFCLK_SAMPLE_RESYNC`, and upper reserved bits.

The `gc_rlcdec` portion includes these major groups:

- RLCG doorbell programming: `RLC_RLCG_DOORBELL_CNTL`, `RLC_RLCG_DOORBELL_STAT`, eight low/high data registers for doorbells 0-3, and `RLC_RLCG_DOORBELL_RANGE`. The control registers expose four 2-bit doorbell modes, a doorbell ID, an ID enable bit, valid status bits, and full-width payload data fields.
- RLC GPU clock and power management: `RLC_GPU_CLOCK_32_RES_SEL`, `RLC_GPU_CLOCK_32`, `RLC_PG_CNTL`, `RLC_DYN_PG_STATUS`, `RLC_DYN_PG_REQUEST`, `RLC_PG_DELAY`, `RLC_PG_DELAY_3`, `RLC_WGP_STATUS`, `RLC_PG_ALWAYS_ON_WGP_MASK`, `RLC_MAX_PG_WGP`, and `RLC_AUTO_PG_CTRL`.
- GPM scheduling and general registers: `RLC_GPM_THREAD_PRIORITY`, `RLC_GPM_THREAD_ENABLE`, `RLC_GPM_GENERAL_0` through `_16`, `RLC_GPM_INT_DISABLE_TH0`, `RLC_GPM_INT_FORCE_TH0`, `RLC_GPM_INT_STAT_TH0`, `RLC_GPM_LEGACY_INT_DISABLE`, and `RLC_PACE_INT_STAT`/`RLC_PACE_INT_DISABLE`.
- FED and error-status surfaces: `RLC_RLCS_FED_STATUS_0`, `RLC_RLCS_FED_STATUS_1`, SPM/GPM UTCL1 error registers, `RLC_CP_STAT_INVAL_STAT`, `RLC_CP_STAT_INVAL_CTRL`, `RLC_FIREWALL_VIOLATION`, and `RLC_PACE_TIMER_INT_0/1`.
- Clock-gating controls: `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_RAMP_CTRL`, and their `_3D` variants.
- SERDES/SRM index and data controls: `RLC_SERDES_RD_INDEX`, `RLC_SERDES_RD_DATA_0` through `_3`, `RLC_SERDES_MASK`, `RLC_SERDES_CTRL`, `RLC_SERDES_DATA`, `RLC_SERDES_BUSY`, `RLC_SRM_CNTL`, `RLC_SRM_GPM_COMMAND_STATUS`, `RLC_SRM_INDEX_CNTL_ADDR_0` through `_7`, `RLC_SRM_INDEX_CNTL_DATA_0` through `_7`, and `RLC_SRM_STAT`.
- UTCL1 controls and status: `RLC_GPM_UTCL1_CNTL_0/1/2`, `RLC_SPM_UTCL1_CNTL`, `RLC_UTCL1_STATUS`, `RLC_UTCL1_STATUS_2`, and SPM/GPM thread-specific UTCL1 error registers.
- RLCV, RLCP, and XT doorbell families: each family has a range register, control register, status register, and four low/high data pairs using the same doorbell mode, ID, validity, and full-width data patterns as RLCG.
- SPP and shader profiling controls: `RLC_SPP_CTRL`, `RLC_SPP_SHADER_PROFILE_EN`, `RLC_SPP_SSF_CAPTURE_EN`, threshold registers, inflight read address/data, profiling info registers, global shader ID/valid, status, private statistics, level max, stall-state update, PBB info, reset, and CAM address/data/ext address/ext data.
- Residency counters: power, clock, deep-sleep, ULV, PCC, and general residency control, event counter, and reference counter registers.
- GFX IH client controls and status: `RLC_GFX_IH_CLIENT_CTRL`, `RLC_GFX_IH_ARBITER_STAT`, and status bitmaps for SE low/high, SDMA, and other clients.
- XT/LX6 microcontroller controls: `RLC_LX6_CNTL`, `RLC_XT_CORE_STATUS`, `RLC_XT_CORE_INTERRUPT`, `RLC_XT_CORE_FAULT_INFO`, reset/reserved registers, `RLC_XT_INT_VEC_FORCE`, `RLC_XT_INT_VEC_CLEAR`, `RLC_XT_INT_VEC_MUX_SEL`, and `RLC_XT_INT_VEC_MUX_INT_SEL`.
- SMU, RLCV, SRM, and IMU command/mailbox registers: `SMU_RLC_RESPONSE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, `RLC_RLCV_COMMAND`, `RLC_SMU_MESSAGE`, `RLC_SMU_MESSAGE_1/2`, `RLC_SRM_GPM_COMMAND`, `RLC_SRM_GPM_ABORT`, `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_1` through `_5`, `RLC_IMU_BOOTLOAD_ADDR_HI/LO`, `RLC_IMU_BOOTLOAD_SIZE`, `RLC_IMU_MISC`, and `RLC_IMU_RESET_VECTOR`.
- Miscellaneous monitor/control registers such as `RLC_STATIC_PG_STATUS`, `RLC_SEMAPHORE_0` through `_3`, `RLC_R2I_CNTL_0` through `_3`, `RLC_CAPTURE_GPU_CLOCK_COUNT_1/2`, `RLC_GPU_CLOCK_COUNT_LSB/MSB_1/2`, `RLC_GPU_CLOCK_COUNT_SPM_LSB/MSB`, `RLC_CPAXI_DOORBELL_MON_*`, `RLC_MEM_SLP_CNTL`, `RLC_SMU_CLK_REQ`, `RLC_SPARE`, and `RLC_CAC_MASK_CNTL`.

The `gc_rlcsdec` portion begins at line 39288 and includes:

- RLCS decode sentinels and exception registers: `RLC_RLCS_DEC_START`, `RLC_RLCS_DEC_DUMP_ADDR`, and `RLC_RLCS_EXCEPTION_REG_1` through `_4`.
- Clock and deep-sleep controls: `RLC_RLCS_CGCG_REQUEST`, `RLC_RLCS_CGCG_STATUS`, `RLC_RLCS_SOC_DS_CNTL`, `RLC_RLCS_GFX_DS_CNTL`, and `RLC_RLCS_GFX_DS_ALLOW_MASK_CNTL`.
- GPM/RLCS status: `RLC_GPM_STAT`, `RLC_RLCS_GPM_STAT`, `RLC_RLCS_GPM_STAT_2`, aborted power-down sequence status, DIDT force-stall control, IOV command/context/schedule/VM-busy registers, GRBM soft reset, PG-change status/read, IH semaphores, WGP status/read, CP/SPM interrupt control and info registers, DSM trigger, and bootload status.
- Power-brake and idle/busy controls: `RLC_RLCS_POWER_BRAKE_CNTL`, `RLC_RLCS_POWER_BRAKE_CNTL_TH1`, `RLC_RLCS_GRBM_IDLE_BUSY_STAT`, `RLC_RLCS_GRBM_IDLE_BUSY_INT_CNTL`, and `RLC_RLCS_CMP_IDLE_CNTL`.
- RLCS scratch/general registers: `RLC_RLCS_GENERAL_0` through `_16`, each full-width `DATA`, plus auxiliary address registers `RLC_RLCS_AUXILIARY_REG_1` through `_4`.
- Single-purpose RLCS controls: `RLC_RLCS_SPM_SQTT_MODE`, `RLC_RLCS_CP_DMA_SRCID_OVER`, `RLC_RLCS_IMU_VIDCHG_CNTL`, `RLC_RLCS_EDC_INT_CNTL`, `RLC_RLCS_KMD_LOG_CNTL1/2`, `RLC_RLCS_GPM_LEGACY_INT_STAT`, `RLC_RLCS_GPM_LEGACY_INT_DISABLE`, and `RLC_RLCS_SRM_SRCID_CNTL`.
- Bootload ID status bitmaps: `RLC_RLCS_BOOTLOAD_ID_STATUS1` maps IDs 0-31 to bits 0-31, and `RLC_RLCS_BOOTLOAD_ID_STATUS2` maps IDs 32-63 to bits 0-31.
- GCR data registers: complete `RLC_RLCS_GCR_DATA_0` and `_1`, each packing two 16-bit phase fields, then the start of `RLC_RLCS_GCR_DATA_2`.

## Control Flow

There is no runtime control flow in this chunk. It contributes compile-time constants for register access helper macros and direct bit manipulation in other C files.

The only structural flow is the generated register order:

1. Finish the `RLC_CLK_COUNT_STAT` register from the previous chunk.
2. Emit a long sequence of `gc_rlcdec` RLC field definitions, grouped by hardware feature and register family.
3. Repeat consistent register templates for RLCG/RLCV/RLCP/XT doorbells and for sets of full-width general, data, counter, and status registers.
4. Transition into `gc_rlcsdec` at line 39288.
5. Emit RLCS decode, exception, sleep, status, interrupt, bootload, power-brake, and scratch register fields.
6. Stop in the middle of `RLC_RLCS_GCR_DATA_2`.

## State

This header does not allocate or mutate C state. Its effective software state is the set of globally visible macro bindings after preprocessing.

The hardware state represented by the macros is broad RLC/RLCS state, including:

- Doorbell configuration, validity, payload data, and address ranges for RLCG, RLCV, RLCP, and XT clients.
- RLC power-gating state, WGP masks/status, static/dynamic PG controls, deep-sleep controls, memory sleep controls, clock-count capture, clock-gating overrides, and residency counters.
- GPM thread priorities/enables, interrupt mask/force/status registers, semaphores, general scratch registers, SRM indexed command/data windows, and SERDES access windows.
- UTCL1 error and control state, CP invalidation status/control, firewall violations, FED error bitmaps, GRBM idle/busy state, IH client state, and power-brake/CMP idle state.
- SPP shader profiling control, capture, threshold, CAM, inflight readback, status, and statistic state.
- XT/LX6 core status, interrupt vectors, fault info, reset vector, and interrupt mux settings.
- SMU/RLC/IMU mailbox and bootload state, including bootload address/size, complete/wait status, firmware ID-loaded bitmaps, and IMU voltage-change handshake bits.
- RLCS GCR phase data and status that continues beyond this chunk.

## Dependencies

The macros in this chunk depend on adjacent generated AMD register headers for register addresses and base indices. For this ASIC family, `gc_11_0_3_sh_mask.h` is paired with `gc_11_0_3_offset.h`, where matching address macros such as `regRLC_RLCG_DOORBELL_CNTL`, `regRLC_PG_CNTL`, `regRLC_RLCS_BOOTLOAD_ID_STATUS1`, and `regRLC_RLCS_GCR_DATA_2` are defined. The same AMDGPU C translation units include this mask header together with offset/default headers and use SOC15 register access helpers.

Downstream code must provide the semantics that are absent here:

- Whether a register is read-only, write-only, read/write, or write-one-to-clear.
- Which fields require preserving reserved bits across read/modify/write sequences.
- Which RLC/RLCS microcontroller state machine or firmware owns a register at a given time.
- Which GPU IP version, XCC instance, virtualization mode, or harvesting configuration makes a register valid.
- How to pair these `_SHIFT`/`_MASK` constants with `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and related AMDGPU helpers.

The file itself also depends on generation from AMD hardware register specifications. It provides constants but no local validation that masks are non-overlapping or semantically safe.

## Risks And Edge Cases

- The chunk starts mid-register. `RLC_CLK_COUNT_STAT` is only fully understandable when combined with the previous lines containing its comment and first shift definitions.
- The chunk ends mid-register. `RLC_RLCS_GCR_DATA_2` has visible shifts for `PHASE_4` and `PHASE_5`, but its masks are defined after line 39992.
- Reserved fields are exposed as ordinary macros. Incorrect full-register writes may set or clear reserved bits unless callers preserve hardware reset values or follow the programming guide.
- Several fields look side-effectful, including `*_INT_CLEAR`, `*_ABORT`, safe-mode requests, soft reset, bootload controls/status, semaphore fields, and command/message mailboxes. The header does not encode write-one-to-clear, polling, ordering, or firmware ownership requirements.
- Repeated doorbell blocks share similar field layouts but have different clients (`RLCG`, `RLCV`, `RLCP`, and `XT`). A consumer that assumes the wrong register address while using the right mask could program the wrong doorbell endpoint.
- Bootload ID bitmaps cover IDs 0-63 across two 32-bit registers. Callers translating an arbitrary firmware ID to `STATUS1`/`STATUS2` must handle the 32-ID boundary carefully.
- Large all-bit masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be treated as 32-bit hardware values. External parsers should avoid signed-width assumptions about the `L` suffix.
- Interrupt status bitmaps for IH clients, SEs, SDMA, GRBM, GPM, SPM, PACE, and legacy events are dense and highly repetitive; generation or copy mistakes are hard to catch by inspection.
- The chunk contains fields for power management, clock gating, firmware bootload, and command mailboxes. These are typically sequencing-sensitive in runtime code, but this generated header cannot express sequencing constraints.

## Unresolved Cross-Chunk References

- The `RLC_CLK_COUNT_STAT` opening comment and earliest shift fields precede line 37515.
- The `RLC_RLCS_GCR_DATA_2` mask definitions, following `RLC_RLCS_GCR_DATA_3`, `RLC_RLCS_GCR_STATUS`, and later RLCS fields continue after line 39992.
- Register address and base-index macros for every field in this chunk are outside this line range, primarily in the paired `gc_11_0_3_offset.h` file.
- Reset/default values are not visible in this `_sh_mask.h` chunk and may live in generated default headers for this or adjacent GC revisions.
- Accessor and sequencing logic using these macros is outside this chunk, notably AMDGPU GFX/RLC/IMU code that includes `gc_11_0_3_sh_mask.h`.
- The meanings of hardware acronyms such as RLC, RLCS, RLCG, RLCV, RLCP, GPM, SRM, SPP, FED, UTCL1, CPAXI, IH, XT, LX6, IMU, SMU, GCR, GRBM, DIDT, IOV, and WGP are not defined in this generated header segment.
