# Chunk Research: chunk_2ffb0d40390c_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 22074-24633

## Scope

This chunk is a data-only slice of the generated AMD GC 9.4.2 register shift/mask header. It defines C preprocessor constants for register bitfield offsets and masks; it contains no functions, structs, enums, branches, loops, or executable statements.

The visible range has 2,127 `#define` lines: 1,059 `__SHIFT` definitions and 1,084 `_MASK` definitions. The count is intentionally uneven because the requested range starts inside `RLC_SERDES_WR_CTRL` and ends inside `SPI_WF_LIFETIME_STATUS_1`.

Visible address-block coverage is:

- Continuation of an RLC register block from the previous chunk through line 22917.
- Complete `gc_rmi_rmidec` block from line 22918 through line 23407.
- Complete `gc_shdec` block from line 23408 through line 24470.
- Start of `gc_shsdec` from line 24471 through the partial `SPI_WF_LIFETIME_STATUS_1` definition at line 24633.

## APIs And Data Defined

The public API surface is the generated macro naming contract used by AMD GPU register access code:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a hardware register field.
- `REGISTER__FIELD_MASK` gives the field mask for the same field.
- Consumers combine these macros with register offsets from `gc_9_4_2_offset.h`, `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY`, and field helpers such as `REG_SET_FIELD`/`REG_GET_FIELD`.

Major visible RLC definitions include:

- `RLC_SERDES_WR_CTRL`, `RLC_SERDES_WR_DATA`, `RLC_SERDES_CU_MASTER_BUSY`, and `RLC_SERDES_NONCU_MASTER_BUSY`, covering SERDES write/read command bits, power controls, BPM data/address fields, SRBM override, and CU/non-CU busy masks.
- `RLC_GPM_GENERAL_0` through `RLC_GPM_GENERAL_15`, scratch address/data, log size/continuation, interrupt disable/force/status fields, static power-gating status, and GPR registers.
- `RLC_SPM_MC_CNTL`, `RLC_SPM_INT_CNTL`, and `RLC_SPM_INT_STATUS`, defining VMID, policy, perf counter, FED, memory type override, and SPM interrupt/status bitfields.
- `RLC_SRM_*` controls for SRM enable/autoincrement, ARAM/DRAM address/data windows, GPM/RLCV command descriptors, FIFO status, index-control address/data slots 0-7, SRM status, and abort.
- `RLC_CSIB_*`, `RLC_CP_SCHEDULERS`, `RLC_LB_THR_CONFIG_*`, `RLC_SEMAPHORE_*`, `RLC_CP_EOF_INT`, `RLC_SPARE_INT`, `RLC_RLCV_SPARE_INT`, and GPU clock counter capture registers.
- `RLC_GPM_UTCL1_CNTL_0` through `_2`, `RLC_SPM_UTCL1_CNTL`, `RLC_PREWALKER_UTCL1_*`, `RLC_UTCL1_STATUS`, `RLC_UTCL1_STATUS_2`, and UTCL1 error-address registers for SPM and GPM threads 0-2.
- RLC EDC/DSM fields: `RLC_EDC_CNT`, `RLC_EDC_CNT2`, `RLC_DSM_CNTL`, `RLC_DSM_CNTLA`, `RLC_DSM_CNTL2`, and `RLC_DSM_CNTL2A`, covering SEC/DED counters and data/select/delay/error-injection controls for RLCG, RLCV, TCTAG, SPM scratch, SRM data/address RAMs, and SE0-SE7 SPM scratch RAMs.

The `gc_rmi_rmidec` block defines RMI configuration/status fields:

- `RMI_GENERAL_CNTL`, `RMI_GENERAL_CNTL1`, and `RMI_GENERAL_STATUS` for burst disable, VMID bypass, xbar muxing, RB harvest enable, loopback, skid FIFO error masking/status, busy bits, XNACK FIFO occupancy, and combined error status.
- `RMI_SUBBLOCK_STATUS0` through `_3` for FIFO occupancy/free-space, PRT FIFO usage, and TCIW inflight counters.
- `RMI_XBAR_CONFIG`, `RMI_XBAR_ARBITER_CONFIG`, and `RMI_XBAR_ARBITER_CONFIG_1` for request/RB muxing, arbiter modes, weighted round-robin settings, stall timers, and xbar input enables.
- `RMI_PROBE_POP_LOGIC_CNTL`, `RMI_UTC_XNACK_N_MISC_CNTL`, `RMI_DEMUX_CNTL`, `RMI_UTCL1_CNTL1`, `RMI_UTCL1_CNTL2`, `RMI_UTC_UNIT_CONFIG`, `RMI_TCIW_FORMATTER0_CNTL`, `RMI_TCIW_FORMATTER1_CNTL`, and scoreboard control/status registers for UTC permissions, invalidation, XNACK timing, write combining, fault data, flush progress, timestamp flushes, and VMID invalidation state.
- `RMI_CLOCK_CNTRL`, `RMI_UTCL1_STATUS`, and `RMI_SPARE*` for dynamic clock busy/wakeup masks, UTCL1 fault/retry/PRT detection, and spare bitfields.

The `gc_shdec` block defines shader program state:

- Pixel, vertex, geometry, hull, export/local shader program resource fields: `SPI_SHADER_PGM_RSRC1_*`, `SPI_SHADER_PGM_RSRC2_*`, `SPI_SHADER_PGM_RSRC3_*`, `SPI_SHADER_PGM_RSRC4_*`, `SPI_SHADER_LATE_ALLOC_VS`, and program address low/high registers.
- Per-stage user SGPR data windows: `SPI_SHADER_USER_DATA_PS_0` through `_31`, `VS_0` through `_31`, `ES_0` through `_31`, `LS_0` through `_31`, and `COMMON_0` through `_31`.
- GS/HS user-data address registers, ES/LS program address registers, GS/VS linkage resource fields, wave limits, CU enable masks, SIMD-disable masks, SGPR/VGPR counts, LDS sizes, trap/exception bits, streamout bits, and FP16 overflow bits.
- Compute dispatch registers: `COMPUTE_DISPATCH_INITIATOR`, dimensions, start coordinates, per-axis full/partial thread counts, pipeline/perf enable bits, program and dispatch packet addresses, scratch base, `COMPUTE_PGM_RSRC1`, `COMPUTE_PGM_RSRC2`, `COMPUTE_PGM_RSRC3`, VMID, resource limits, static thread management for SE0-SE7, temp-ring size, restart coordinates, thread trace, misc restore/crawler bits, dispatch/threadgroup IDs, relaunch payload, wave restore address, shader checksum, user data 0-15, dispatch end, and nowhere.

The `gc_shsdec` block starts with debug and lifetime instrumentation:

- `SX_DEBUG_1` for SX/DB quad credit and optimization-disable controls.
- `SPI_PS_MAX_WAVE_ID`, `SPI_START_PHASE`, and `SPI_GFX_CNTL`.
- `SPI_DSM_CNTL`, `SPI_DSM_CNTL2`, and `SPI_EDC_CNT` for SPI memory DSM data selection, single-write/error-injection, injection delay selection, and SEC/DED counters.
- `SPI_CONFIG_PS_CU_EN` for pixel-shader CU enable and packer-specific CU masks.
- `SPI_WF_LIFETIME_CNTL`, `SPI_WF_LIFETIME_LIMIT_0` through `_9`, and the beginning of `SPI_WF_LIFETIME_STATUS_0` through `_1`, defining sample period, enable, warning thresholds, maximum count fields, and interrupt-sent state.

## Control Flow

There is no runtime control flow in this chunk. The macros affect behavior only after other driver code includes this header and uses the constants in register programming paths.

Typical consuming flow:

1. GC 9.4.2 implementation code includes both `gc/gc_9_4_2_offset.h` and this `gc/gc_9_4_2_sh_mask.h`.
2. The code chooses a register offset using generated `reg*` offset macros, often through SOC15 register helpers.
3. Field helpers or hand-written bit operations mask and shift values using the definitions in this file.
4. MMIO paths write configuration fields or read status/count fields from hardware.

The file therefore provides compile-time metadata for RLC, RMI, shader-stage, compute-dispatch, SPI, SX, EDC, and DSM control flows implemented elsewhere. It does not define ordering, polling loops, interrupt handling, synchronization, or legal sequencing for those hardware operations.

## State And Data Effects

This header has no mutable software state. The constants describe hardware state layouts that consumers can read or modify.

Hardware state surfaces visible in this range include:

- RLC SERDES command state, GPM/SPM/SRM scratch/log windows, RLC semaphore and interrupt bits, SRM transfer command FIFOs, UTCL1 controls, prewalker triggers, GPU clock counter capture, EDC counters, and DSM/error injection controls.
- RMI crossbar, arbitration, demux, UTC/UTCL1 translation, XNACK, VMID invalidation, scoreboard flush, FIFO occupancy, dynamic clock, and spare configuration/status state.
- Shader-stage program resource state for PS/VS/GS/HS/ES/LS and common user data registers, including program base addresses, SGPR/VGPR allocations, LDS size, CU/SIMD enablement, trap/exception configuration, streamout controls, and wave limits.
- Compute-dispatch state, including dispatch dimensions, starting coordinates, thread counts, program and scratch addresses, resource limits, static CU masks for shader engines 0-7, restart state, thread tracing, relaunch state, wave restore address, and user data.
- SPI/SX instrumentation state for debug controls, DSM/EDC counters, pixel-shader CU enablement, and wavefront lifetime warning/status registers.

Several visible registers are status or event fields rather than simple configuration fields. Examples include `*_BUSY`, FIFO empty/full/occupancy fields, `*_ERROR`, `*_INT*`, `*_STATUS*`, EDC SEC/DED counts, flush in-progress/done fields, `CRAWLER_DONE_*`, and `SPI_WF_LIFETIME_STATUS_*`. Correct read/write semantics must come from the hardware spec and consuming driver code; this chunk only provides bit positions.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`; the shift/mask macros are not sufficient for MMIO access without those offsets.
- Direct GC 9.4.2 consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`, both of which include the matching offset and shift/mask headers.
- Register access depends on AMDGPU/SOC15 helper conventions such as `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY`, `WREG32*`, `RREG32*`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- KFD and GFX code outside this chunk uses many of the compute and shader register names, including `COMPUTE_RESOURCE_LIMITS`, `COMPUTE_NUM_THREAD_*`, `COMPUTE_PGM_RSRC*`, `COMPUTE_STATIC_THREAD_MGMT_SE*`, and debug trap registers in adjacent parts of the same generated header.
- Field semantics depend on the AMD GC 9.4.2 hardware register database that generated the header. This chunk does not define reset values, access type, side effects, privilege requirements, legal enum values, or required programming order.
- Neighbor chunks of the same file define boundary-split registers and additional address blocks needed for a complete per-file understanding.

## Risks And Invariants

- Macro names are part of the compile-time API. Renaming a field or changing stage/instance suffixes can break token-pasted register-table code even when the numeric mask is unchanged.
- Shift and mask values must remain synchronized. A correct mask with an incorrect shift can silently program the wrong bits.
- Many fields occupy high bits, including masks such as `0x80000000L`, `0xC0000000L`, `0xF0000000L`, and `0xFFFF0000L`; consumers must preserve 32-bit unsigned behavior and avoid signed truncation surprises.
- Several field names themselves end in `MASK`, producing macros such as `RMI_GENERAL_CNTL__SKID_FIFO_0_OVERFLOW_ERROR_MASK_MASK` and `RMI_CLOCK_CNTRL__DYN_CLK_RB0_BUSY_MASK_MASK`. These are generated names, not duplication errors, and manual cleanup would break the naming contract.
- Repeated register families must keep their indices and stage suffixes aligned: `RLC_GPM_GENERAL_0` through `_15`, `RLC_SRM_INDEX_CNTL_*_0` through `_7`, `SPI_SHADER_USER_DATA_*_0` through `_31`, `COMPUTE_STATIC_THREAD_MGMT_SE0` through `_SE7`, and `SPI_WF_LIFETIME_LIMIT_0` through `_9`.
- Status, interrupt, FIFO, EDC, DSM, invalidation, and error-injection fields can have side effects or hardware-specific clear semantics. Generic read-modify-write code must avoid writing unrelated status bits when updating adjacent configuration fields.
- Reserved fields are explicitly masked in many registers. Consumers should not infer that reserved bits are writable or stable just because masks exist.
- The generated header should be treated as ASIC-spec data. Manual edits are high risk unless regenerated or verified against the authoritative register database and the matching offset header.

## Unresolved Cross-Chunk References

- Lines before 22074 contain the beginning of `RLC_SERDES_WR_CTRL`, including shifts for `BPM_ADDR`, `POWER_DOWN`, `POWER_UP`, `P1_SELECT`, `P2_SELECT`, `WRITE_COMMAND`, `READ_COMMAND`, `RDDATA_RESET`, `SHORT_FORMAT`, and `BPM_DATA`; this chunk starts at `SRBM_OVERRIDE__SHIFT`.
- The address-block marker for the initial RLC section is outside this range, so the exact generated address-block name for lines 22074-22917 must be taken from the previous chunk.
- Lines after 24633 contain the missing `SPI_WF_LIFETIME_STATUS_1__INT_SENT_MASK` and the remaining `SPI_WF_LIFETIME_STATUS_*` definitions, plus later `gc_shsdec` registers.
- The matching offset definitions for all registers in this chunk are outside the range in `gc_9_4_2_offset.h`.
- The driver code that sequences RLC SRM commands, RMI/UTCL1 invalidations, shader program setup, compute dispatch setup, DSM/EDC injection, and wavefront lifetime handling is outside this header chunk.
- Legal values for multi-bit fields such as RLC SRM `OP`, `DEST_MEMORY`, RMI xbar/demux/scoreboard modes, shader resource fields, compute order modes, DSM injection controls, and SPI lifetime sample periods are not defined here.
