# Chunk Research: chunk_d354d2ea00d6_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`  
Line range: 27136-29732

## Scope

This chunk is a generated AMD GC 9.0 register shift/mask header slice. It contains C preprocessor constants only: `*_SHIFT` bit positions and `*_MASK` values for hardware register fields. There are no C functions, structs, enums, local variables, branches, loops, or executable statements in this range.

The slice starts at `CP_CE_UCODE_DATA` and covers command-processor/RLC microcode and virtualization fields, GC and SE CAC indirect power-accounting fields, SQ wave/debug fields, and DIDT/EDC throttling fields for SQ, DB, TD, and TCP. It ends at `DIDT_TCP_EDC_ROLLING_POWER_DELTA`.

## APIs And Exports

The exported API is macro-only. Each register field is represented with the generated forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk defines 2,146 `#define` lines under 438 register/comment anchors. The macros provide bit-layout data for AMDGPU and power-management code that combines them with companion `mm...`, `ix...`, or `reg...` address macros and register access helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_DIDT`, and indirect GC CAC/DIDT accessors.

## Register Groups

The opening CP/RLC/GRBM group exposes microcode, broadcast, indexing, and virtualization fields:

- `CP_CE_UCODE_DATA`, `CP_HYP_CE_UCODE_DATA`, `CP_HYP_MEC*_UCODE_*`, and `CP_MEC_ME*_UCODE_*` define full-width firmware data payload fields and 17-bit microcode address fields for CE and MEC engines.
- `RLC_GPM_UCODE_ADDR` and `RLC_GPM_UCODE_DATA` define RLC GPM microcode address/data fields, with reserved high address bits.
- `GRBM_GFX_INDEX_SR_SELECT`, `GRBM_GFX_INDEX_SR_DATA`, `GRBM_GFX_CNTL_SR_SELECT`, and `GRBM_GFX_CNTL_SR_DATA` expose per-instance/shader-array/shader-engine indexing and pipe/ME/VMID/queue selectors.
- `GRBM_CAM_INDEX`, `GRBM_HYP_CAM_INDEX`, `GRBM_CAM_DATA`, and `GRBM_HYP_CAM_DATA` expose CAM index and remap-address fields.
- `RLC_GPU_IOV_*` defines SR-IOV/virtualization control and status fields: VF enable/count, context size/location/offset, VM busy masks, VF/PF doorbell status/set/clear, VF masks, scheduler block metadata, command type/execute/status, active function ID, scheduler quanta/defaults, IOV ucode and scratch address/data, F32 enable/reset, SDMA preempt/save/restore status, SMU/RLC responses, virtual reset requests, interrupt disable/force, and SDMA VM-busy status.
- `RLC_RLCV_TIMER_*`, `RLC_HYP_SEMAPHORE_*`, and `RLC_CLK_CNTL` define timer, hypervisor semaphore client, and RLC clock-control bits.

The `gccacind` address block defines graphics-core CAC fields:

- `GC_CAC_CNTL`, `GC_CAC_OVR_SEL`, and `GC_CAC_OVR_VAL` configure CAC enable, threshold, block ID, signal ID, and full-width override select/value payloads.
- `GC_CAC_WEIGHT_*` registers assign 16-bit signal weights for BCI, CB, CBR, CP, DB, DBR, GDS, IA, LDS, PA, PC, SC, SPI, SQ, SX, SXRB, TA, TCC, TCP, TD, VGT, WD, CU, EA, RMI, UTCL2/ATCL2, UTCL2 router, UTCL2 VML2, and UTCL2 walker blocks. Many registers pack two 16-bit weights; unused upper halfwords are explicitly masked where fewer signals exist.
- `GC_CAC_ACC_*` registers expose full-width accumulator fields for the same major blocks, including lower/upper SQ accumulator pairs and repeated CU, EA, UTCL2 router/VML2/walker accumulators.
- `GC_CAC_OVRD_*` registers expose per-block override select/value bitfields with widths varying by block fanout.

The `secacind` block mirrors a small shader-engine CAC interface with `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL`.

The `sqind` block exposes shader queue wave and interrupt debug fields:

- `SQ_DEBUG_STS_GLOBAL*` and `SQ_DEBUG_STS_LOCAL` expose busy bits and FIFO/wave-level readbacks.
- `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_HW_ID`, `SQ_WAVE_GPR_ALLOC`, `SQ_WAVE_LDS_ALLOC`, `SQ_WAVE_IB_STS`, `SQ_WAVE_PC_LO/HI`, `SQ_WAVE_INST_DW0/DW1`, `SQ_WAVE_IB_DBG0/DBG1`, `SQ_WAVE_FLUSH_IB`, `SQ_WAVE_TTMP0` through `SQ_WAVE_TTMP15`, `SQ_WAVE_M0`, and `SQ_WAVE_EXEC_LO/HI` define wavefront debug, execution, trap, allocation, instruction-buffer, PC, temporary, and EXEC-mask readback fields.
- `SQ_INTERRUPT_WORD_*` registers define packed context ID, VMID, privilege, trap, status, wave ID, SIMD ID, SE/SH/CU addressing, message type, client ID, encoding, and payload fields used to build or decode SQ interrupt words.

The `didtind` block defines dynamic inductive-droop throttling and EDC fields for four units:

- `DIDT_SQ_*`, `DIDT_DB_*`, `DIDT_TD_*`, and `DIDT_TCP_*` repeat the same broad control model for shader queues, depth block, texture data, and texture cache pipe.
- `CTRL0`, `CTRL1`, `CTRL2`, `STALL_CTRL`, `TUNING_CTRL`, `STALL_AUTO_RELEASE_CTRL`, and `CTRL3` expose DIDT enable/reset/clock override, phase offset, high-power threshold, min/max power, max delta, interval sizing, stall delays, max stalls allowed, throttle policy, trigger/power low bits, stall-pattern width, level combining, stall qualification, force-stall, and stall-delay-enable fields.
- `STALL_PATTERN_1_2`, `3_4`, `5_6`, and `7` pack 15-bit stall patterns, with unused high bits.
- `WEIGHT0_3`, `WEIGHT4_7`, and `WEIGHT8_11` pack four 8-bit weights per register.
- `EDC_CTRL`, `EDC_THRESHOLD`, `EDC_STALL_PATTERN_*`, `EDC_STATUS`, `EDC_STALL_DELAY_*`, `EDC_OVERFLOW`, and `EDC_ROLLING_POWER_DELTA` expose EDC enable/reset/clock override, force-stall, throttle trigger, stall-pattern width, write-power-delta permission, GC/SE EDC enable and policy, status, per-subunit stall delays, overflow counters, and full-width rolling power delta fields.

## Control Flow

There is no local executable control flow. Runtime behavior is created by code outside this header:

1. A caller includes the matching GC 9.0 address and shift/mask headers.
2. The caller selects a register address macro and one or more field macros.
3. Helper macros shift values by `__SHIFT`, apply `_MASK`, and issue MMIO or indirect register reads/writes.
4. Firmware-loading, virtualization, wave-debug, power-tuning, or interrupt code then branches on the extracted register values.

The hardware flows implied by this chunk include CP/MEC/RLC firmware upload, GRBM instance selection, SR-IOV scheduling and reset handling, GC CAC/SE CAC power accounting, SQ wave state capture, SQ interrupt-word decoding, and DIDT/EDC power-throttle programming.

## State

This file stores no software state. It describes the packing of hardware-backed register state.

State represented by these fields includes:

- Firmware and microcode state: CE/MEC/RLC ucode address/data windows and RLC IOV ucode/scratch data.
- Virtualization state: active VF/PF identity, VF enable masks, doorbell status, scheduler metadata, command execution/status, context save location, busy VM masks, reset requests, SDMA save/restore state, and interrupt force/disable masks.
- Indexing and broadcast state: GRBM shader-engine/shader-array/instance selectors, broadcast-write enables, queue/VMID/pipe/ME selectors, and CAM remapping fields.
- Power-accounting state: CAC thresholds, block/signal selectors, per-block weights, accumulators, and override select/value fields across GC, SE, UTCL2, EA, RMI, and CU-related blocks.
- Wave debug state: SQ mode/status/trap flags, hardware IDs, GPR/LDS allocation, IB status/debug data, PC/instruction data, TTMP registers, M0, EXEC masks, and interrupt-word payload fields.
- DIDT/EDC state: enable/reset bits, power thresholds, interval controls, stall policies, stall patterns, per-unit weights, EDC thresholds/status, stall delays, overflow counters, and rolling power deltas.

The macro names imply some access direction, for example `*_STATUS`, `*_BUSY_STATUS`, `*_RESPONSE`, `*_OVERFLOW`, `*_RESET`, `*_SET`, `*_CLR`, and `*_FORCE`, but the header does not encode read-only, write-only, write-one-to-clear, sticky, self-clearing, reset-value, or valid-enumeration semantics.

## Dependencies

Direct dependencies are the C preprocessor and matching generated GC 9.0 register address headers. These masks are not useful on their own; consumers need the corresponding register offsets and AMDGPU register helpers.

Observed include users of `gc_9_0_sh_mask.h` in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`

Representative downstream patterns visible in the tree:

- `gfx_v9_0.c` writes CP and MEC ucode address/data registers during firmware loading and reads SQ wave registers for wave-state dumps.
- `soc15.c` provides GC CAC indirect read/write helpers via `mmGC_CAC_IND_INDEX` and `mmGC_CAC_IND_DATA`.
- Power-management code such as `smu7_powertune.c` uses CAC and DIDT register fields to construct power-tuning tables.
- Similar field names exist in other GC-generation headers, so consumers must include the ASIC-specific header that matches the selected register address file and hardware generation.

## Risks And Invariants

- **Generated-interface fragility:** A wrong shift or mask silently targets the wrong hardware bits. Sensitive areas here include firmware upload windows, RLC IOV scheduling/reset fields, GRBM broadcast fields, SQ wave debug fields, and DIDT/EDC throttle controls.
- **Access semantics are absent:** The macros do not prevent writes to status-only fields or reads from write-only command/clear fields. Correct handling must come from the hardware contract and consumer code.
- **Reserved and unused bits:** Many registers explicitly define `RESERVED` or `UNUSED_0` masks. Read-modify-write consumers should preserve reserved bits unless the hardware documentation says otherwise.
- **Repeated-family drift:** CAC weights/accumulators/overrides and DIDT/EDC fields repeat across many blocks. A generator or merge error can affect one block while neighboring blocks still look correct.
- **Cross-generation hazards:** Some names recur in GC 9.4.x, GC 10.x, GC 11.x, and GC 12.x headers with different field sets or semantics. Reusing GC 9.0 masks with another address map would be unsafe.
- **Full-width masks and high bits:** Many payloads are `0xFFFFFFFFL`, and several control/status bits use bit 31. Consumers should keep operations in 32-bit unsigned register space and avoid signed-long assumptions.
- **Power and virtualization side effects:** DIDT/EDC and SR-IOV fields can affect GPU throttling, scheduling, reset, and interrupt behavior. Incorrect programming can produce hangs, missed interrupts, failed VF/PF transitions, or unstable power behavior.

## Unresolved Cross-Chunk References

- The previous chunk contains the CP/RLC/GRBM register fields immediately before `CP_CE_UCODE_DATA`, including related CP ucode address registers not visible in this slice.
- The next chunk continues after `DIDT_TCP_EDC_ROLLING_POWER_DELTA` and is needed for later DIDT blocks and the rest of the file tail.
- Companion GC 9.0 address headers are required to map these shift/mask macros to MMIO or indirect register offsets.
- Runtime firmware-loading, wave-debug, SR-IOV, CAC, and DIDT/EDC programming sequences are outside this generated header.
- Hardware documentation is required for access permissions, reset values, legal field values, side effects, and sequencing constraints; this chunk only exposes bit layout.
