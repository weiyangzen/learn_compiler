# Chunk Research: chunk_defb6a0e9dc3_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`
Line range: 13974-19167

## Scope

This chunk is a middle slice of the generated AMD GFX 8.0 GCA register shift/mask header. It contains 5,194 preprocessor `#define` lines: 2,597 `_MASK` macros and 2,597 matching `__SHIFT` macros. There are no C functions, structs, enums, declarations, branches, or executable statements in this range.

The range starts inside the `SQ_THREAD_TRACE_MASK` register-field definitions, at the `SQ_STALL_EN` shift after earlier fields for thread-trace size and mask selection. It ends inside `VGT_DEBUG_REG1`, after the `gog_out_prim_valid` mask/shift pair and before the next chunk's remaining VGT debug fields. This means both chunk boundaries split larger generated register families.

## APIs And Data Defined

- The public API is a large set of generated preprocessor constants named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- `_MASK` values are pre-positioned bit masks for a field inside a 32-bit GFX register or packed hardware word.
- `__SHIFT` values are the least-significant bit positions used by helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and `WREG32_FIELD`.
- The constants are not register offsets. For this GFX 8.0 family, the matching register-address header present in the repo is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_d.h`.
- The first major visible block is `SQ_*`: shader queue thread tracing, user data, token/perf masks, load-balancer counters, EDC counters, buffer/image resource descriptor words, sampler descriptor words, flat scratch/M0/indexed access, wave debug/status/register-allocation fields, shader memory config, thread-trace output-token layouts, SQ interrupt words, and packed instruction encodings (`SOP*`, `VOP*`, `MUBUF`, `MTBUF`, `MIMG`, `SMEM`, `DS`, `FLAT`, `VINTRP`).
- The `CGTT_*`, `SX_*`, `TCC_*`, `TCA_*`, `TCI_*`, `TD_*`, `TA_*`, and `TCP_*` groups define clock-gating, debug, cache, texture, data-path, address-hashing, policy, watchpoint, EDC, status, and performance-counter fields for shader export, texture/cache, and texture-data blocks.
- The `TC_CFG_*` policy registers define dense 2-bit policies for L1/L2 load, store, and atomic behavior. These appear as repeated `POLICY_0` through `POLICY_31` or `POLICY_15` field sets.
- The `GDS_*` groups define global data share status, protection-fault, EDC, debug, direct read/write, atomic, GWS resource, ordered-append, per-VMID base/size/mask, reset, context-switch, and performance-counter fields.
- The `VGT_*`, `IA_*`, and `WD_*` groups define input-assembler, vertex grouper/tessellator, workload distributor, draw/DMA initiator, primitive, tessellation, streamout, shader-stage, geometry-shader, debug, clock-gating, and busy/status fields.
- The final visible debug groups, especially `WD_DEBUG_REG*`, `IA_DEBUG_REG*`, and `VGT_DEBUG_REG0/1`, expose internal ready/valid, FIFO, busy, pipe, SE routing, DMA, draw, tessellation, primitive grouping, and clock-valid signals.

## Control Flow

This chunk has no local runtime control flow. It influences driver behavior indirectly:

1. AMDGPU, KFD, and PowerPlay source files include `gca/gfx_8_0_sh_mask.h` together with generated register-address definitions.
2. Driver code calls field helpers such as `REG_SET_FIELD(value, REG, FIELD, x)`, `REG_GET_FIELD(value, REG, FIELD)`, and `WREG32_FIELD(REG, FIELD, x)`.
3. Those helpers token-paste the visible `REG__FIELD_MASK` and `REG__FIELD__SHIFT` constants to compose write values or extract read values.
4. MMIO helpers then write or read the corresponding GFX 8.0 hardware registers.

Concrete consumers visible in this repo include `amdgpu/gfx_v8_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v8.c`, KFD VI queue/MQD managers, VI platform code, SDMA/VCE files that share the generated header set, and SMU/PowerPlay GFX8 code.

## State And Data Effects

- The header itself has no mutable software state and performs no hardware access.
- Consumers use these constants to mutate or inspect GPU hardware state: SQ thread trace buffers and interrupts, shader memory modes, descriptor interpretation, cache policy, texture/cache invalidation, watchpoints, clock gating, EDC accounting, GDS/GWS resources, draw and DMA initiation, streamout buffers, tessellation rings, shader-stage enablement, and low-level VGT/IA/WD debug state.
- Several field families are read-only status surfaces: busy bits, FIFO empty/full flags, ready/valid handshakes, EDC counters, protection-fault latches, wave status, and debug-register internals.
- Other fields are control surfaces: reset bits, enable bits, cache invalidate controls, policy selectors, address/base/size fields, clock-gating overrides, shader-stage controls, draw/DMA initiator fields, and queue/wave commands such as `SQ_CMD`.
- The packed instruction encoding macros are data-layout metadata, not MMIO fields. They allow code or debug tooling to decode or build AMD GCN instruction words consistently with the hardware ISA.
- Repeated structures are common. Examples include per-counter selector/lo/hi registers, per-VMID GDS windows, GWS resource reset bits 0-63, streamout buffer 0-3 fields, and debug pipeline signals across multiple IA/WD/VGT debug registers.

## Dependencies

- Direct dependency: the C preprocessor. Every item is consumed by macro token pasting and constant folding.
- Register-address dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_d.h` supplies the `mm...` register offsets for the same GFX 8.0 register names.
- Consumer helpers: AMDGPU/KFD register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD`, `RREG32`, and `WREG32`.
- Runtime users visible in this repository include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v8.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_vi.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_common.h`
- Cross-ASIC generated headers such as `gfx_8_1_sh_mask.h` and later `gc_9_0_sh_mask.h` carry similar field families. They are useful for comparison but not authoritative for this GFX 8.0 header.
- The authoritative source for field encodings, reset values, legal values, and side effects is outside this chunk, likely AMD's generated ASIC register database and hardware specification.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong shift or mask can silently read or write the wrong hardware bits while still compiling.
- Each `_MASK` macro must stay paired with the same field's `__SHIFT` macro. This chunk is internally pair-balanced, but the start and end boundaries split larger register groups.
- Full-width masks such as `0xffffffff` and high-bit masks such as `0x80000000` are expected for payload, address, data, status, and reset fields. Width alone is not suspicious.
- Many fields are control/status bits with hardware side effects: cache invalidation, reset, interrupt, EDC, protection-fault, GDS/GWS resource, clock-gating, debug, and command fields. A one-bit drift can cause hangs, lost interrupts, stale cache state, incorrect fault attribution, or context-switch corruption.
- Dense repeated fields are easy to regenerate or review incorrectly. The `TC_CFG_*_POLICY_*`, `GDS_GWS_RESET*`, and per-VMID GDS/GWS/OA groups require exact sequential bit layout.
- Some names contain doubled semantic suffixes, for example `MASK_MASK`, because the hardware field itself is named `MASK`. Consumers depend on exact token names and should not normalize them.
- Debug register fields expose internal pipeline signals and may change across ASIC revisions. Reusing GFX 8.0 field positions for GFX 8.1/GC 9.0 without the matching header would be unsafe even when names look similar.
- Because this is generated hardware ABI metadata, manual edits should be treated as high risk unless they are regenerated and checked against the matching address header and ASIC source data.

## Unresolved Cross-Chunk References

- Lines before 13974 contain the beginning of the `SQ_THREAD_TRACE_*` block, including `SQ_THREAD_TRACE_SIZE` and earlier `SQ_THREAD_TRACE_MASK` field definitions needed for a complete thread-trace summary.
- Lines after 19167 continue from `VGT_DEBUG_REG1`; this chunk cannot describe the rest of the VGT debug register family or later generated definitions.
- This chunk does not include the file prologue, include guard, license, or generator metadata, so the complete generation context is outside the requested range.
- The matching register offsets and any special register aliases are in `gfx_8_0_d.h`, not in this chunk.
- Runtime semantics of legal field values require consumer code and hardware documentation. The chunk shows bit layout, not value enumerations, reset defaults, privilege rules, write-one-to-clear behavior, or sequencing constraints.
- Complete per-file analysis should merge this report with adjacent chunk reports to verify that every register family has all mask/shift pairs and that no line-boundary split loses a field.
