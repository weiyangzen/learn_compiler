# Chunk Research: chunk_3438d55d33fa_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 22336-24780

## Scope

This chunk is a middle slice of the generated AMD GC 9.0 shader/register mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,161 `#define` entries for register field low-bit positions and masks. The macro convention is the generated AMD register-header API: `REGISTER__FIELD__SHIFT` gives a field's shift, and `REGISTER__FIELD_MASK` gives the packed mask. These constants are intended to be paired with matching register address macros from `gc_9_0_offset.h` and consumed by AMDGPU register helpers such as field setters/getters and MMIO write paths.

## APIs And Data Defined

This chunk exports compile-time bitfield metadata for several GC 9.0 register blocks:

- RLC SPM/performance monitor fields: the slice starts inside `RLC_SPM_SE_MUXSEL_ADDR`, then covers `RLC_SPM_SE_MUXSEL_DATA`, many per-block `RLC_SPM_*_PERFMON_SAMPLE_DELAY` registers, global mux select address/data, ring read pointer, segment threshold, RLC perfmon clock/control/select registers, GPU IOV perf counter control/read/write address/data fields, and RMI perf counter select/control fields.
- UTCL2 performance counter fields: `addressBlock: gc_utcl2_atcl2pfcntldec` defines `ATC_L2_PERFCOUNTER0_CFG`, `ATC_L2_PERFCOUNTER1_CFG`, and `ATC_L2_PERFCOUNTER_RSLT_CNTL`; `addressBlock: gc_utcl2_vml2pldec` defines `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG` and `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`.
- RLC control and status fields under `addressBlock: gc_rlcpdec`: `RLC_CNTL`, `RLC_STAT`, safe-mode and SMU/RLCV command/response registers, timestamp and GPM timer registers, interrupt/status fields, load-balance controls, clock-gating controls, power-gating controls, serdes master masks/busy/status/data fields, GPM scratch/general/log fields, SRM command/status/index/data fields, CSIB address/length fields, UTCL1/prewalker/R2I/UTCL2 controls and error/status fields, and RLC spare interrupt fields.
- Power/gating fields under `addressBlock: gc_pwrdec`: `CGTS_SM_CTRL_REG`, readback controls, TCC disable masks, and repeated compute-unit power-gating control blocks from `CGTS_CU0_*` through the beginning of `CGTS_CU8_TA_SQC_CTRL_REG`.

The CGTS CU definitions are highly regular. For each complete CU instance in this chunk, the header describes SP0, LDS/SQ, TA/SQC, SP1, and TD/TCPF control registers. Most paired-unit registers use the same field pattern: a 7-bit unit value, an override bit, a two-bit busy override, LS override, and SIMD-busy override for a low unit at bits 0-11 and a second unit at bits 16-27. Some `TA_SQC` entries are single-sided in this range, notably several CU instances where only `TA` fields are present.

## Control Flow

There is no runtime control flow in this chunk. All visible content is declarative macro data evaluated by the C preprocessor.

Typical consuming flow outside this file is:

1. GC 9.0 implementation code includes `gc/gc_9_0_offset.h` for register addresses and `gc/gc_9_0_sh_mask.h` for field shifts/masks.
2. Driver code composes or decodes register values with AMDGPU helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or direct mask/shift expressions.
3. The resulting values are written to or read from hardware registers through SOC15/MMIO register access helpers.

Within this range, the constants mostly support RLC performance monitoring, RLC safe-mode and microcontroller control, UTCL2 performance counters, RLC load balancing and power management, and CGTS compute-unit clock/power gating configuration. Any sequencing requirements are imposed by the hardware programming paths outside this header.

## State And Data Effects

This chunk has no mutable local state and performs no reads or writes. Its constants describe mutable hardware state in GC 9.0 devices:

- RLC SPM and RMI perf counter registers select events, modes, sample delays, counter windows, ring pointers, and result controls.
- GPU IOV perf counter fields select VF IDs and counter IDs for virtualized performance counter access.
- RLC control/status and safe-mode fields enable or step the RLC, report busy state, coordinate safe-mode handshakes with SMU/RLCV, expose timer/interrupt state, and gate RLC/GPM/SRM activity.
- Load-balance and power-gating fields describe CU masks, always-active CU masks, max power-gated CU values, dynamic/static power-gating status, and auto power-gating behavior.
- Serdes and SRM fields describe indirect register access, master mask/busy bits, command/status handshakes, and indexed control data.
- CGTS fields describe clock-gating, light-sleep/deep-sleep, readback selection, TCC disable masks, and per-CU unit override/busy controls.

Because this is preprocessor metadata, incorrect values would not corrupt C memory directly. The practical failure mode is silent hardware misprogramming: a consumer can set, preserve, clear, or poll the wrong bit when a mask, shift, or macro name is wrong.

## Dependencies

- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`. This chunk only defines field shifts and masks, not MMIO register addresses.
- Local GC 9.0 consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- Register access depends on common AMDGPU/SOC15 helper macros that token-paste field names or combine `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants.
- The definitions are ASIC contract data. Similar names exist across other GC generations and MMHUB headers, but GC 9.0 consumers must use the GC 9.0-specific offsets and masks together.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can redirect a register operation to a reserved bit or unrelated hardware field while still compiling cleanly.
- Macro spelling is API surface. Generated and hand-written consumers can rely on exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names, including repeated instance suffixes such as `CGTS_CU7_TD_TCP_CTRL_REG`.
- Reserved masks are explicit and should not be treated as writable feature fields. Many registers define broad `RESERVED` masks, and consumers need read-modify-write behavior that preserves reserved state where required by hardware documentation.
- Repeated register families must stay aligned by instance. The `MC_VM_L2_PERFCOUNTER0_CFG` through `7` group and the `CGTS_CU0_*` through `CGTS_CU8_*` groups are vulnerable to copy/paste or generation drift that would compile but affect the wrong counter or compute-unit block.
- Several fields are full 32-bit payloads, such as mux select data, ring pointers, timestamps, timers, scratch/general data, and SRM/index data. Consumers cannot assume every macro describes a narrow field.
- This slice starts and ends at register-boundary-adjacent partial data, so chunk-local completeness checks must account for definitions immediately outside the requested range.
- The file is generated-style hardware data. Manual edits risk divergence from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- The comment heading for `RLC_SPM_SE_MUXSEL_ADDR` is immediately before this chunk at line 22335. Lines 22336-22337 in this chunk contain only that register's `PERFMON_SEL_ADDR` shift and mask.
- Lines before this chunk contain the preceding `RLC_SPM_PERFMON_SEGMENT_SIZE` register, including its mask definitions at lines 22328-22334. Any merged report should avoid treating line 22336 as the start of the whole SPM perfmon group.
- The chunk ends inside `CGTS_CU8_TA_SQC_CTRL_REG`. Lines 24781-24785 after this range provide the corresponding `TA_*_MASK` definitions, and line 24786 begins `CGTS_CU8_SP1_CTRL_REG`.
- The full header's include guard, earlier GC register field groups, later CGTS CU8/CU9+ groups, remaining power-register fields, and closing `#endif` are outside this chunk.
- Absolute register addresses, register instance indexing, and base-index information are outside this mask header and must be resolved through `gc_9_0_offset.h` and SOC15 access metadata.
- Runtime programming order for RLC, SPM, SRM, UTCL2 perf counters, and CGTS power-gating controls is not visible here; it is defined by consumers in the AMDGPU, AMDKFD, PowerPlay, and related GC 9.0 implementation files.
