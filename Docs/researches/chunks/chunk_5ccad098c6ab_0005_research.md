# Chunk Research: chunk_5ccad098c6ab_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 9638-12153

## Scope

This chunk is a middle slice of the generated AMD GC 9.2.1 shift/mask register-field header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or owned runtime data. The visible API is a set of globally visible `#define` symbols in the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` pattern used by AMDGPU register helper macros.

The range starts inside `GCEA_IO_WR_PRI_URGENCY_MASK`: shifts for `CID19_MASK` through `CID31_MASK` and the complete mask half are visible, but the register comment and earlier CID shifts are before the chunk. It then covers the tail of the `GCEA` arbitration/performance block, the `gc_tcdec` texture/cache block, the `gc_shdec` shader and compute block, and the beginning of `gc_cppdec` command-processor definitions. It ends inside `CP_RB_VMID`, after the three VMID shift macros but before the matching masks at lines 12154-12156.

Within the requested range there are 2,140 `#define` macros: 1,062 `__SHIFT` macros, 1,078 `_MASK` macros, and comments/address-block labels for grouping. The mask excess is caused by the chunk starting in the middle of `GCEA_IO_WR_PRI_URGENCY_MASK`; the final `CP_RB_VMID` group is incomplete in the other direction.

## APIs And Register Families

The exported API surface is compile-time bitfield metadata. Consumers combine these macros with register-offset headers and register access helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET`.

Major visible families:

- `GCEA` arbitration, credits, reserve, latency, and perf counter fields. The chunk includes IO write urgency CID bits, read/write quantization thresholds, SDP arbitration limits, DRAM/IO read/write priorities, credit fields, tag/VCC/VCD reserve fields, SDP request control, GCEA miscellaneous arbitration/link-manager bits, latency sampler selectors, and two perf counter configuration groups.
- `gc_tcdec` cache/texture client fields. `TCP_INVALIDATE`, `TCP_STATUS`, `TCP_CNTL`, channel steering, address config, credit, buffer hash control, L1/L2 load/store/atomic policy registers, volatile flags, TCI status/control, TCC control/redundancy/execution-disable/DSM controls, TCC writeback/invalidate and soft reset, and TCA control/burst/DSM fields define cache behavior, steering, policy, busy state, and diagnostic controls.
- `gc_shdec` pixel/vertex/geometry/hull/local shader fields. The chunk covers `SPI_SHADER_PGM_RSRC3_PS`, PS program address/resource registers, `SPI_SHADER_USER_DATA_PS_0..31`, VS program/resource/late-allocation registers, `SPI_SHADER_USER_DATA_VS_0..31`, GS/ES/HS/LS program address/resource fields, GS/HS user-data address registers, `SPI_SHADER_USER_DATA_ES_0..31`, `SPI_SHADER_USER_DATA_LS_0..31`, and `SPI_SHADER_USER_DATA_COMMON_0..31`.
- Shader resource fields include VGPR and SGPR counts, priority, float mode, privilege, DX10 clamp, debug and IEEE mode, component counts, CU group enable/disable fields, FP16 overflow controls, scratch enable, user SGPR counts, trap and exception bits, streamout enables, LDS sizing, wave limits, CU masks, SIMD disable masks, and lock thresholds.
- Compute dispatch and program fields. `COMPUTE_DISPATCH_INITIATOR`, dimensions, start/restart coordinates, thread counts, pipeline/perfcount enables, program address, dispatch packet address, scratch base, `COMPUTE_PGM_RSRC1/2`, VMID, resource limits, static thread management per SE, temporary ring size, thread trace, dispatch/threadgroup IDs, relaunch controls, wave restore address, shader checksum, `COMPUTE_USER_DATA_0..15`, `COMPUTE_DISPATCH_END`, and `COMPUTE_NOWHERE` describe compute launch and execution state.
- `gc_cppdec` command-processor fields. The visible start of this address block includes DFY debug/control/status/address/data/command registers, EOP queue wait time, CPC MGCG sync timing, CPC interrupt metadata, CP virtualization status, GFX error reporting, CPG/CPC/CPF UTCL1 control fields, AQL SMM status, CP ring base/control/read-pointer/address/buffer-size/polling fields, CP interrupt enable/status, device ID, pipe/ring priority counters, ring priorities, fatal error controls, and the first three shifts of `CP_RB_VMID`.

## Control Flow

There is no runtime control flow in this header segment. The effective structure is declarative:

1. Comment lines name a register or address block.
2. `__SHIFT` macros define the least-significant bit position for each field.
3. `_MASK` macros define the corresponding bit range.
4. Repeated hardware instances are represented by repeated macro names such as shader user-data slots, compute coordinates, TCC/TCA controls, DFY data registers, and CP ring/pipe priority registers.

Runtime control flow appears only in external AMDGPU consumers. Those users paste register and field names into macros, use the generated mask/shift constants to pack or extract bitfields, then perform MMIO reads or writes. For example, nearby GC-family code uses CP interrupt fields with `REG_SET_FIELD(..., CP_INT_CNTL, CNTX_BUSY_INT_ENABLE, ...)` and compute/register table code references `COMPUTE_PGM_RSRC1`; this chunk supplies the field layout but not the call-site logic.

## State And Data Effects

This chunk owns no storage and mutates no state directly. Its constants define how external code interprets or changes hardware state.

Important encoded state includes:

- GCEA arbitration state: urgency masks by client ID, quantization thresholds, read/write priority groups, credit/reserve limits, request limiting, link-manager thresholds, early write-return bits, latency sampler selections, and perf counter selectors/modes.
- TC/TCC/TCA cache state: invalidation start bits, busy/status flags, address swizzle and steering, L1/L2 policy controls, volatile behavior, TCC control and DSM configuration, redundancy and execution-disable masks, writeback/invalidate/reset triggers, burst masks, and TCA DSM controls.
- Shader program state: program base low/high fields, program resource allocation fields, wave/CU/SIMD enablement, scratch/trap/exception settings, streamout and LDS controls, user SGPR counts, and full-width per-stage user data payloads.
- Compute state: dispatch dimensions, starts, restarts, thread counts, pipeline/performance enable flags, program and scratch addresses, resource limits, VMID, CU masks per shader engine, temporary ring sizes, dispatch IDs, relaunch payload/type bits, wave restore address, checksum, and user data.
- Command-processor state: debug data windows, EOP wait timing, CPC interrupt source/PASID/address reporting, virtualization status, GFX error source flags, UTCL1 page/fault/cache controls, ring-buffer base/control/read-pointer/polling fields, interrupt enable/status bits, priorities, fatal-error controls, and partial VMID mapping.

Several fields likely have side effects when written by consumers, especially invalidation, soft reset, interrupt enable/status, fatal error, GFX error, UTCL1, and ring-buffer control fields. This header does not encode access type, reset value, write-one-to-clear behavior, privilege requirements, or sequencing constraints.

## Dependencies

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`, is required to map these register names to addresses. This chunk provides bit positions only.
- Includes observed in this tree pair this file with `gc_9_2_1_offset.h` from `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c` and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`.
- AMDGPU register helper layers depend on exact macro names. Token-pasting helpers expect both `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` to exist for fields they update.
- Hardware behavior depends on GC 9.2.1 generated register metadata outside this slice: reset values, valid encodings, reserved-bit policy, instance addressing, and side effects are not present here.
- The chunk is tightly coupled to adjacent chunks because both the first and last register groups are split across chunk boundaries.

## Risks And Invariants

- Numeric exactness is the primary invariant. A one-bit error in a mask or shift can compile cleanly while programming the wrong hardware bit.
- Macro spelling is an API contract. Renaming a field or normalizing repeated generated names would break token-pasting consumers even if the numeric value stayed the same.
- Shift/mask pairs must remain consistent. Single-bit masks should match `1 << SHIFT`; multi-bit masks must preserve the generated field width. The split `CP_RB_VMID` group cannot be validated from this chunk alone because its masks are immediately after line 12153.
- Full-width fields such as shader user data, compute coordinates, DFY data registers, and many address/payload registers use `0xFFFFFFFFL`, while high-address fields often expose only 8 or 16 bits. Consumers must not infer field width from naming alone.
- Many repeated blocks are similar but not interchangeable. PS, VS, GS, HS, ES, LS, common shader user data, compute user data, CP ring fields, and TCC/TCA controls have small field-name and width differences that should remain generated as-is.
- Reserved or diagnostic fields are addressable by macros in this range, but the header does not prove they are safe for arbitrary writes. `CP_GFX_ERROR`, UTCL1 control, fatal-error, interrupt, VMID, and ring-buffer fields are especially high impact because they affect fault handling, scheduling, and GPU recovery.
- Boundary-local reporting can be misleading. `GCEA_IO_WR_PRI_URGENCY_MASK` appears to have more masks than shifts in this chunk because shifts for CID0-CID18 are in the previous chunk; `CP_RB_VMID` appears to have shifts only because its masks are in the next chunk.

## Unresolved Cross-Chunk References

- Previous chunk: `GCEA_IO_WR_PRI_URGENCY_MASK` register comment and shifts for `CID0_MASK` through `CID18_MASK`.
- Previous chunks: include guard, file generation metadata, earlier GCEA read urgency fields, and earlier GC register families that establish surrounding generated-header context.
- Next chunk: `CP_RB_VMID` masks for `RB0_VMID`, `RB1_VMID`, and `RB2_VMID`, plus following CP VMID, write-pointer, doorbell, and scheduler fields.
- Other generated headers: GC 9.2.1 register offsets, base/index headers, and any enum/value definitions needed to interpret field encodings.
- Runtime users: the exact AMDGPU code paths that program most GCEA, TC/TCC/TCA, shader, compute, and CP fields are outside this chunk, so this report cannot determine which fields are actively used for a particular ASIC, firmware path, or power-management mode.
