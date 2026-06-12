# Chunk Research: chunk_8ff3b049b923_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 7591-10039

## Scope

This chunk is a middle slice of the generated GC 12.1.0 shader/register bitfield mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range.

The range defines 2,162 `#define` entries. The macro API follows the AMD generated register-header convention: `REGISTER__FIELD__SHIFT` gives the field low-bit position, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these definitions with matching register address macros from `gc_12_1_0_offset.h` and common register access helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, and `RREG32_SOC15`.

## APIs And Data Defined

The chunk exports compile-time field metadata for SDMA1, GRBM, command processor, primitive assembler, geometry, watchdog/UTCL1, and compute-dispatch registers:

- SDMA1 public, microcontroller, instruction-cache, performance, and clock-gating fields. The range starts inside `SDMA1_SDMA_PUB_REG_TYPE1`, continues through `SDMA1_SDMA_PUB_REG_TYPE2/3`, `SDMA1_SDMA_VM_CNTL`, `SDMA1_SDMA_MCU_CNTL`, SDMA instruction-cache base/control/op fields, `SDMA1_SDMA_MCU_DM_FROM_RST_ADDR_OFFSET`, SDMA performance counter selectors/results for counters 0-5, and `SDMA1_GFX_ICG_SDMA_CTRL`.
- GRBM fields under `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_grbmdec`: control/read timeout, skew, global and per-SE status, power control, soft reset, clock enable, trap, scratch, read/write/IOV error, invalid pipe, fence, RSMU, UTCL2 invalidation range, SA unit disable, and chicken-bit registers.
- Command processor fields under `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cpdec`: CPC/CPF debug, status, busy and stalled status registers, GRBM free counts, privileged-violation addresses, scratch access, halt hysteresis, generic CP busy/stall/stat registers, ring read/write pointer registers, queue threshold/availability/status registers, command index/data, interrupt debug, debug data, and private violation address fields.
- Primitive assembler and geometry-front-end fields under `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_padec`: VGT FIFO depth/latency registers, IA and WD UTCL1 control/status registers, GE watchdog/status/private-control fields, GFX pipe control, GS wave-id, VGT reset debug, and SA unit disable.
- Compute shader dispatch and state fields under `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_shdec`: `COMPUTE_DISPATCH_INITIATOR`, dispatch dimensions/start/thread counts, pipeline/perfcount enables, program and dispatch packet addresses, scratch bases, `COMPUTE_PGM_RSRC1/2/3`, VMID/resource limits/temp ring, restart coordinates, request control, user accumulators, shader checksum/DDID/interleave, logical XCC and TG chunk controls, CU destination/static thread management across SE0-SE8, `COMPUTE_USER_DATA_0` through `31`, relaunch payload registers, and wave restore address fields.

Several groups are intentionally repetitive by instance number. Examples include SDMA performance counter selectors/results 0-5, GRBM status per SE, compute destination/static thread management per SE, and 32 compute user data registers. These repeated macro names are part of the exported API because generated tables and token-pasting register helpers rely on exact instance suffixes.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly by enabling other driver code to build, mask, set, clear, or decode hardware register fields.

Typical consuming flow:

1. GC 12.1.0 implementation files include `gc_12_1_0_offset.h` for register addresses and `gc_12_1_0_sh_mask.h` for field layouts.
2. Driver code reads or builds a 32-bit register value using these shift and mask constants, commonly through field helper macros.
3. The result is written to MMIO registers, submitted in register programming tables, or decoded while polling/reporting hardware state.

The control-sensitive fields in this chunk describe hardware operations rather than C branches: SDMA freeze/status/cache/perf behavior, GRBM idle/reset/status polling, CP queue and stall state, GE/VGT reset/status control, and compute dispatch/relaunch/resource programming.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layouts for mutable GPU hardware state:

- SDMA1 fields affect copy-engine register grouping, VM command control, microcontroller halt/reset/debug state, instruction-cache base/control/invalidation state, performance counter selection/results, and SDMA clock-gating overrides.
- GRBM fields expose global graphics activity, per-SE busy/clean signals, request-pending bits, soft reset selectors, clock/power controls, trap/watchdog paths, scratch storage, read/write error state, invalid-pipe diagnostics, fence ranges, and virtualization/error reporting.
- CP/CPC/CPF fields expose command processor pipeline status, busy/stalled breakdowns, ring/queue read-write state, debug selection/data, interrupt debug bits, private violation addresses, and queue threshold/availability fields.
- PA/GE/VGT/IA/WD fields expose front-end FIFO depths, UTCL1 fault/status/control bits, watchdog controls, geometry engine private control/status, and reset debug state.
- Compute fields describe dispatch dimensions and launch initiation, shader program resource packing, VMID and resource-limit state, scratch and program addresses, temporary ring sizing, CU targeting, user data payloads, relaunch state payloads, and wave restore addresses.

Many masks are full-register payloads such as address low words, debug data, scratch data, compute dimensions, user data, CU enable masks, and counter values. Other masks are narrow status or control bits packed into shared 32-bit registers.

## Dependencies

- Direct in-tree consumers of this GC 12.1.0 mask header include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.c`, `sdma_v7_1.c`, `mes_v12_1.c`, `amdgpu_amdkfd_gfx_v12_1.c`, `soc_v1_0.c`, `imu_v12_1.c`, `gfxhub_v12_1.c`, plus KFD files `kfd_mqd_manager_v12_1.c` and `kfd_device_queue_manager_v12_1.c`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`, supplies `reg...` address constants and base-index information. This chunk only supplies field shifts and masks.
- Common AMDGPU/SOC15 register helpers depend on exact macro spellings of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The SDMA definitions are paired with SDMA v7.1 driver code; GRBM/CP status and reset definitions are paired with graphics idle, reset, interrupt, debug, and register-dump paths; compute register definitions are paired with KFD MQD/queue programming and graphics compute setup paths.
- Similar register families appear in other generation headers, but the numeric values here are the GC 12.1.0 hardware contract and should not be inferred from earlier GC versions.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask can silently program or decode the wrong hardware field.
- Macro names are an API. Renaming or changing instance suffixes can break token-pasting helpers, generated register tables, or KFD/AMDGPU code even if the numeric value remains correct.
- Repeated register families must stay aligned across instances. SDMA performance counter 0-5, compute user data 0-31, and compute per-SE management registers are especially copy/paste-sensitive.
- Chunk-local validation cannot prove complete register definitions at the boundaries because this range begins and ends inside register groups.
- Reserved fields are defined in several status/control groups. Consumers should preserve reserved bits unless the hardware programming guide explicitly permits writes.
- Full-width masks such as `0xFFFFFFFFL` are valid in this file; tooling should not assume every `_MASK` narrows a bitfield.
- This is generated-style ASIC data. Manual edits risk divergence from the authoritative register database, the matching offset header, and peer GC 12.1.0 generated files.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the start of `SDMA1_SDMA_PUB_REG_TYPE1`, including its heading and earlier shift definitions. This chunk starts at `SDMA1_SDMA_PUB_REG_TYPE1__SDMA_UTCL1_PAGE__SHIFT` and then provides the remaining visible masks for that register.
- Lines after this chunk complete `COMPUTE_RELAUNCH2`, adding `IS_STATE` and all masks, then continue into `COMPUTE_RELAUNCH2_STATE_PAYLOAD`.
- The full header include guard, earlier generated register families, later generated register families, and closing `#endif` are outside this chunk.
- Absolute MMIO addresses and base-index constants are outside this file in `gc_12_1_0_offset.h`; they cannot be derived from this chunk alone.
- The actual driver control paths that consume these fields are outside this chunk. The visible include search identifies GC 12.1.0 AMGPGPU/KFD consumers, but this chunk does not by itself show which fields are actively used for any specific ASIC or firmware path.
