# Chunk Research: chunk_3f2da25ffe5d_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 22230-24960

## Scope

This chunk is a middle slice of the generated AMD GC 11.5.0 shader-mask header. It contains data-only C preprocessor definitions for register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, executable statements, or include-guard transitions visible in this range.

The chunk begins inside the `SPI_RESOURCE_RESERVE_CU_3` field group, at the mask definitions after that group's shift definitions were already emitted in the previous chunk. It then covers complete repeated SPI resource-reservation groups, a large `gc_gfxudec` command-processor/register-control address block, and the beginning/middle of the `gc_cprs64dec` RS64/MES/MEC/GFX command-processor block. The range ends inside `CP_GFX_RS64_GP1_HI0`: only the shift macro is visible; the corresponding mask macro is on the next line outside this chunk.

The requested range contains 2,090 visible `#define` lines. The two visible address-block markers are `gc_gfxudec` at line 22481 and `gc_cprs64dec` at line 23832.

## APIs And Data Defined

The public API surface is the macro namespace exported by this generated header. Consumers use names of the form:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit position of a field.
- `<REGISTER>__<FIELD>_MASK` for the bit mask of that field.

These macros are consumed by AMDGPU register helpers and register-table code through token-pasting conventions, especially helpers that set or read fields by symbolic register and field names. The chunk does not define register offsets; those live in the matching `gc_11_5_0_offset.h`.

Major visible macro families:

- `SPI_RESOURCE_RESERVE_CU_3` through `SPI_RESOURCE_RESERVE_CU_15`: per-CU reserve fields for `VGPR`, `SGPR`, `LDS`, `WAVES`, and `BARRIERS`. `CU_3` is partial in this chunk; `CU_4` through `CU_15` are complete here.
- `SPI_RESOURCE_RESERVE_EN_CU_0` through `SPI_RESOURCE_RESERVE_EN_CU_15`: enable/type/queue masks for compute-unit resource reservation.
- `CP_EOP_*`, `CP_PIPE_STATS_*`, and many `CP_VGT_*`/`CP_PA_*` counter registers: end-of-pipe completion address/data/fence fields and low/high 64-bit pipeline statistics counters.
- `SCRATCH_REG0` through `SCRATCH_REG7`, `SCRATCH_REG_ATOMIC`, and `SCRATCH_REG_CMPSWAP_ATOMIC`: command-processor scratch data and atomic immediate/id/op fields.
- `CP_APPEND_*`, `CP_*ATOMIC*_PREOP_*`, `CP_ME_MC_*`, `CP_SIG_SEM_*`, and `CP_WAIT_SEM_*`: append/fence data, atomic pre-operation values, ME memory controller read/write controls, and semaphore wait/signal addressing.
- `CP_DMA_PFP_*`, `CP_DMA_ME_*`, `CP_DMA_CNTL`, and `CP_DMA_READ_TAGS`: command DMA controls for PFP and ME engines, including VMID, TMZ, cache policy, volatile bits, source/destination selectors, command byte count, address halves, and status/tag fields.
- `CP_PFP_IB_CONTROL`, `CP_PFP_LOAD_CONTROL`, `CP_SCRATCH_*`, `CP_RB_OFFSET`, `CP_IB*`, `CP_ST_*`, and command-address registers: indirect buffer, ring buffer, state/preamble buffer, and command-buffer metadata fields.
- `CP_EOP_DONE_EVENT_CNTL`, `CP_EOP_DONE_DATA_CNTL`, `CP_DB_*`, `CP_DRAW_INDX_INDR_*`, `CP_DISPATCH_INDR_*`, `CP_INDEX_*`, and `CP_SAMPLE_STATUS`: EOP event/data controls, draw/dispatch indirect addresses, index-base/type fields, and sampled graphics-pipeline activity bits.
- `CP_ME_COHER_*`: ME coherency control, base, size, and status fields.
- `RLC_GPM_PERF_COUNT_0/1` and `GRBM_GFX_INDEX`: RLC performance counter selectors and graphics broadcast/index routing fields.
- `VGT_*` and `GE_*`: primitive/index setup, instance/index limits, tessellation-ring memory, GE subgroup/primitive-group control, stereo, user VGPRs, VRS rate, fast-launch dimensions, and GS output primitive type.
- `PA_*`, `SQ_THREAD_TRACE_USERDATA_*`, `SQC_CACHES`, `TA_CS_BC_BASE_ADDR*`, and `DB_OCCLUSION_COUNT*`: rasterizer/scissor/trap-screen state, shader trace user data, SQC cache invalidate/complete fields, texture/border-color base address fields, and occlusion counters.
- `GDS_*`: GDS read/write/burst, atomics, GWS resource state, ordered-append controls, streamout counters, and GS scratch data.
- `SPI_CONFIG_CNTL*`, `SPI_WAVE_LIMIT_CNTL`, `SPI_GS_THROTTLE_CNTL*`, and `SPI_ATTRIBUTE_RING_*`: SPI arbitration, power-save, timeout, wave-limit, GS throttle, and attribute-ring fields.
- `CP_MES_*`: MES RS64 program counter, interrupt vectors, control, pipe priorities, scratch/status/cause registers, cache control, timers/counters, doorbells, general-purpose registers, local apertures, interrupt data, and DC aperture tables.
- `CP_MEC_*`: MEC RS64 equivalents for program counter, vector, ISA mode, control, interrupts, timer compare, general-purpose registers, local apertures, interrupt data, and DC aperture tables.
- `CP_CPC_IC_OP_CNTL`, `CP_GFX_CNTL`, and `CP_GFX_RS64_*`: CPC instruction-cache controls, graphics engine selection/configuration, GFX RS64 interrupt/cache/local aperture/performance/timer/general-purpose fields. This family continues beyond the chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order, grouped by hardware register/address block.

The typical consuming flow is indirect:

1. A GC 11.5.0 source file includes `gc_11_5_0_offset.h` and `gc_11_5_0_sh_mask.h`.
2. Driver code names a register and field through helper macros such as field-get/set/update helpers.
3. Token-pasting resolves the field name to the `__SHIFT` and `_MASK` macros in this header.
4. Register access helpers combine values with masks/shifts before MMIO reads or writes using offsets from the matching offset header.

Because these are compile-time constants, they affect runtime behavior only through the generated values used by later register access. A wrong bit position or mask can cause a later read-modify-write to alter the wrong hardware bits while still compiling cleanly.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layout for mutable hardware state owned by GC command, shader, geometry, rasterizer, cache, GDS, MES, MEC, and GFX RS64 blocks.

Visible hardware state represented by this slice includes:

- Per-CU SPI resource reservation and reservation-enable state.
- Command-processor EOP completion/fence state, append/fence state, scratch registers, atomic pre-operation values, semaphores, DMA engines, indirect-buffer metadata, and draw/dispatch indirect addressing.
- Graphics pipeline counters and activity/status bits for VGT, GE, PA, SC, DB, SQ/SQC, TA, and RLC/GRBM routing/performance facilities.
- GDS read/write, atomic, GWS, ordered append, and streamout accounting state.
- SPI scheduling, throttling, power-save, wave-limit, and attribute-ring configuration.
- MES/MEC/GFX RS64 execution state, including program counters, interrupt state, cache operations, timer compare registers, general-purpose registers, local address apertures, doorbells, DC apertures, and performance-counter selectors.

The visible macros encode both read-only status fields and writeable control fields. The header does not state access policy; consumers must rely on the hardware register specification and surrounding driver code to know whether a field is read-only, write-one-to-clear, latched status, or normal configuration.

## Dependencies

- The direct in-tree include found for this generated GC 11.5.0 mask header is `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`, paired with `gc/gc_11_5_0_offset.h`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`; this chunk supplies field layouts, while the offset header supplies register addresses.
- Field access depends on AMDGPU register helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`, plus SOC15 MMIO helpers used by consumers. These helpers depend on exact token names ending in `__SHIFT` and `_MASK`.
- The generated header sits among closely related ASIC versions such as `gc_11_0_0_sh_mask.h`, `gc_11_0_3_sh_mask.h`, `gc_12_0_0_sh_mask.h`, and `gc_12_1_0_sh_mask.h`. Many fields have the same values across versions, but GC 11.5.0 must be treated as a distinct hardware contract.
- Hardware meaning depends on AMD GC/GFX register specifications not present in this chunk. Names expose likely roles, but reset values, access permissions, side effects, and legal enum values are external.

## Risks And Invariants

- The primary invariant is exact generated-register-map fidelity. Manual edits to a shift or mask can silently corrupt hardware programming even when the build succeeds.
- Macro names are part of the API. `REG_SET_FIELD`/`REG_GET_FIELD` style consumers rely on exact register and field spelling; renames or suffix changes are source-breaking.
- Shift/mask pairs must remain consistent. For a field with shift `n`, the mask must cover the intended bit range at that position. The chunk includes many single-bit control/status fields and many full-width `0xFFFFFFFFL` data fields.
- Repeated families must stay numerically regular where hardware expects instance repetition: CU 0-15 enable masks, MES/MEC DC aperture 0-15 base/mask/control triplets, MES/MEC interrupt data 16-31, and GDS streamout counter groups.
- Partial chunk boundaries can look like malformed groups. `SPI_RESOURCE_RESERVE_CU_3` lacks its shift definitions in this chunk, and `CP_GFX_RS64_GP1_HI0` lacks its mask definition in this chunk.
- Several masks intentionally cover reserved or unused bits, such as `RESERVED`, `UNUSED`, and `RSVD` fields. A cleanup pass must not remove these macros simply because they are not active feature fields; consumers or diagnostics may still name them.
- Address halves and aligned-low-address masks are easy to misuse. Many low-address fields start at bit 2 or bit 3 and mask off alignment bits, while high-address fields often expose only 8 or 16 bits.
- Status/control fields share registers in several families, such as cache invalidate/complete or doorbell enable/hit. Incorrect read-modify-write usage can acknowledge or clear hardware state unexpectedly, but access semantics cannot be derived from this header alone.
- The visible direct include is in gfxhub code, while much of this chunk names broader CP/SPI/GE/GDS/MES/MEC/GFX fields. Some fields may be present for generated completeness rather than direct use in this repository subset.

## Unresolved Cross-Chunk References

- Lines before 22230 contain the start of `SPI_RESOURCE_RESERVE_CU_3`, including its `VGPR`, `SGPR`, `LDS`, `WAVES`, and `BARRIERS` shift macros.
- Lines after 24960 contain `CP_GFX_RS64_GP1_HI0__RD_WR_SELECT_HI_MASK`, the remaining `CP_GFX_RS64_GP*` families, later RS64/GFX fields, and eventually the rest of the generated header.
- The `gc_gfxudec` block starts in this chunk but may have related register definitions in earlier/later chunks of the same file; only visible field groups were assessed here.
- The `gc_cprs64dec` block starts here and continues beyond the requested line range, so the whole MES/MEC/GFX RS64 register-map shape cannot be fully validated from this chunk.
- Register offsets, base indexes, and absolute MMIO address construction are outside this file's line range and require the matching `gc_11_5_0_offset.h` plus SOC15 base data.
- Runtime users for many visible CP/SPI/GDS/MES/MEC fields were not established inside the chunk. Their behavior must be checked against broader AMDGPU code and hardware documentation during a merged per-file pass.
