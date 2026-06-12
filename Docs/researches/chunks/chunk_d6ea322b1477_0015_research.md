# Chunk Research: chunk_d6ea322b1477_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`  
Line range: 35149-37579

## Scope

This chunk is a generated AMD GC 11.0.0 register bitfield mask header segment. It exports preprocessor constants only: each visible hardware register field is represented by `__SHIFT` and `MASK` macros. There are no C functions, structs, enums, inline helpers, or runtime branches in this range.

The chunk starts in the middle of the broader RLC SPP register group at `RLC_SPP_INFLIGHT_RD_ADDR` and ends partway through `ICG_GL1C_CLK_CTRL`; the remaining `ICG_GL1C_CLK_CTRL` mask macros continue after line 37579.

## APIs and Exports

The public API surface is 2,164 `#define` macros consumed by driver code that composes, masks, reads, or decodes MMIO register values. The naming contract is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted field mask.
- Full-width data registers use `0xFFFFFFFFL` masks; partial fields use narrower masks with reserved-bit coverage where the hardware spec exposes reserved regions.

Major register groups in this chunk:

- `RLC_SPP_*`: SPP inflight-read data, profiling, global shader ID, busy/status, PVT level counters, stall state, PBB pipe override info, reset bits, CAM access, and SPP memory sleep override controls.
- `RLC_RLCP_DOORBELL_*` and `RLC_XT_DOORBELL_*`: doorbell range, mode, ID enable, validity, and four low/high data pairs for RLCP and XT paths.
- Residency counters: `RLC_POWER_RESIDENCY_*`, `RLC_CLK_RESIDENCY_*`, `RLC_DS_RESIDENCY_*`, `RLC_ULV_RESIDENCY_*`, `RLC_PCC_RESIDENCY_*`, and `RLC_GENERAL_RESIDENCY_*` expose reset, enable, ack, overflow, event, and reference counter fields.
- Interrupt-handler client status: `RLC_GFX_IH_CLIENT_CTRL`, `RLC_GFX_IH_ARBITER_STAT`, `RLC_GFX_IH_CLIENT_SE_STAT_L/H`, `RLC_GFX_IH_CLIENT_SDMA_STAT`, and `RLC_GFX_IH_CLIENT_OTHER_STAT` describe masks, clear bits, per-client buffer level/loading/overflow/protocol error bits, and arbiter grant state.
- RLC embedded-core and interrupt-vector control: `RLC_LX6_CNTL`, `RLC_XT_CORE_STATUS`, `RLC_XT_CORE_INTERRUPT`, `RLC_XT_CORE_FAULT_INFO`, `RLC_XT_CORE_ALT_RESET_VEC`, `RLC_XT_INT_VEC_FORCE`, `RLC_XT_INT_VEC_CLEAR`, mux selection, and GPU clock count registers.
- RLC/SMU/SRM/IMU command and bootload path: `SMU_RLC_RESPONSE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, `RLC_RLCV_COMMAND`, `RLC_SMU_MESSAGE*`, `RLC_SRM_GPM_COMMAND`, `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_*`, `RLC_IMU_BOOTLOAD_*`, `RLC_IMU_MISC`, and `RLC_IMU_RESET_VECTOR`.
- `gc_rlcsdec` address block, starting at line 35958: `RLC_RLCS_*` macros for exception registers, CGCG/DS controls, GPM status, virtualization/IOV status, page-gating changes, IH semaphores, WGP status, CP/SPM/SDMA interrupts, bootload status, power brake, GRBM idle/busy, general scratch registers, bootload ID status registers, IMU messaging/telemetry/RAM handshakes, UTCL2 controls, and RLC/IMU status.
- `gc_pfvfdec_rlc` address block, starting at line 36850: PF/VF visible RLC safe mode, SPM sample/MC/interrupt info, CSIB address/length, CP scheduler/eof/spare interrupts.
- `gc_pwrdec` address block, starting at line 36974: power and clock-gating masks for TCC, GS/NGG, PA, SC, SQG, SQ ALU/TEX/LDS, SP, TA, DB, CB, CP/CPF/CPC/RLC, GCEA, GL1, CHI, and the beginning of GL1C clock control.

## Control Flow

There is no executable control flow in this chunk. The effective flow is declarative and follows the hardware register-address-block order emitted by AMD's register-generation tooling:

1. Continue an RLC SPP-related block from the previous chunk.
2. Define RLCP, residency-counter, IH, XT core, XT doorbell, RLC/SMU/IMU, and memory-sleep bitfields.
3. Switch to `gc_rlcsdec` at line 35958 and define RLCS decoder/control/status register fields until `RLC_RLCS_DEC_END` at line 36847.
4. Switch to `gc_pfvfdec_rlc` at line 36850 and define PF/VF-facing RLC masks through spare interrupt registers.
5. Switch to `gc_pwrdec` at line 36974 and define clock-gating/power-control masks; the chunk stops during `ICG_GL1C_CLK_CTRL`.

Any runtime behavior comes from consumers that include this header and use these masks with MMIO accessors or register update helpers elsewhere in the AMDGPU driver.

## State Semantics

The macros describe hardware state rather than software-owned state:

- Busy and lifecycle state: `RLC_SPP_STATUS`, `RLC_GPM_STAT`, `RLC_RLCS_GPM_STAT`, `RLC_RLCS_GPM_STAT_2`, `RLC_RLCS_BOOTLOAD_STATUS`, `RLC_RLCS_RLC_IMU_STATUS`, and `RLC_RLCS_IMU_RLC_STATUS` expose bits for busy, power, clock, light-sleep, bootload, GFXOFF allowance, RLC-alive, and error conditions.
- Counters and telemetry: PVT level counters, residency event/reference counters, GPU clock count MSB/LSB, SDMA interrupt histories, IMU telemetry current/voltage/temperature fields, and EOF/spare counters are encoded as bit ranges.
- Control and command state: safe-mode command/message/response fields, SMU/SRM command/argument registers, reset bits, doorbell modes and valid bits, auto-ack controls, interrupt clear/ack controls, and power-brake hysteresis fields can be written by driver or firmware flows depending on the register.
- Clock/power gating state: `CGTT_*`, `ICG_*`, `*_MGCG_OVERRIDE`, and related masks represent soft override, stall override, hysteresis, on-delay, and force-on fields used to tune or disable clock gating for graphics blocks.
- Reserved fields are explicitly masked in many registers. Consumer code must preserve or write documented values for these bits according to the register access pattern used outside this header.

## Dependencies

This header depends on the rest of the generated GC 11.0.0 register header set:

- Address/offset macros for the same registers are expected in companion files such as `gc_11_0_0_offset.h` or related ASIC register headers; this file only supplies bit shifts and masks.
- Consumer code normally depends on Linux AMDGPU MMIO helpers and register-update macros to combine these masks with actual register addresses.
- The values are tied to GC 11.0.0 hardware. Reusing them for a different ASIC revision risks programming the wrong fields even if register names appear similar.
- The chunk's address-block markers (`gc_rlcsdec`, `gc_pfvfdec_rlc`, `gc_pwrdec`) are comments, not C symbols, but they preserve the hardware block grouping used by generated register documentation and by human readers.

## Risks

- The chunk begins and ends inside logical register groups. `RLC_SPP_INFLIGHT_RD_ADDR` starts immediately before the requested range, and `ICG_GL1C_CLK_CTRL` continues after the requested range; a merged per-file report must join neighboring chunk findings before claiming complete coverage.
- Because these are untyped preprocessor constants, incorrect consumers can combine a mask with the wrong register without compile-time protection.
- Several similarly named registers exist in multiple domains, for example `RLC_SAFE_MODE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, RLCP versus XT doorbell registers, and common status fields in both `RLC_GPM_STAT` and `RLC_RLCS_GPM_STAT`. Copy/paste use of the wrong prefix would be hard to detect statically.
- Some field names appear generated directly from hardware specs, including spelling/case irregularities such as `DYMANIC_WGP_STATUS_CHANGED` and `CMP_power_status`. Code search and generated comparisons must preserve exact macro names.
- Reserved masks occupy broad bit ranges in many control registers. Read-modify-write logic in consumers must avoid unintentionally changing reserved bits.
- The clock-gating override masks in `gc_pwrdec` can affect power/performance/stability if used incorrectly; this header itself does not encode valid programming sequences or reset defaults.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the start of `RLC_SPP_INFLIGHT_RD_ADDR` and earlier SPP threshold/register definitions.
- Next chunk context is needed to finish `ICG_GL1C_CLK_CTRL`; line 37579 defines only `GLOBAL_CLK_OVERRIDE_MASK`, with the remaining masks following after the requested range.
- Whole-file context is needed to identify include guards, generated-file provenance comments, companion offset headers, and any earlier/later address blocks outside this slice.
- Runtime semantics for safe-mode handshakes, SMU/RLC command sequencing, IMU bootload/RAM handshakes, residency counter programming, IH client handling, and clock-gating override policy must be resolved from AMDGPU driver source files that include this header.
