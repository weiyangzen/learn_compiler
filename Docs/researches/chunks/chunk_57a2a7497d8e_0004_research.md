# Chunk Research: chunk_57a2a7497d8e_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 7507-9883

## Scope

This chunk is a middle slice of the generated AMD GC 11.0.3 shader/mask header. It contains C preprocessor `#define` constants for register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, or executable statements.

The requested range starts inside the `IA_UTCL1_STATUS_2` field list, then covers the remainder of the `gc_padec` address block, complete `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, and `gc_gdsdec` blocks, and the beginning of `gc_rbdec`. It ends partway through the `DB_DEBUG5` shift definitions before the rest of that register's shifts and all of its masks.

## APIs And Data Defined

The public surface in this chunk is a set of macro pairs named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these with matching register-offset macros from the GC 11.0.3 offset header and AMDGPU register helpers to update individual MMIO bitfields.

The visible register families are:

- PA/GE/WD/VGT front-end and primitive assembly controls: `WD_CNTL_STATUS`, `CC_GC_PRIM_CONFIG`, `WD_QOS`, `WD_UTCL1_CNTL`, `WD_UTCL1_STATUS`, `IA_UTCL1_CNTL`, `IA_UTCL1_STATUS`, `CC_GC_SA_UNIT_DISABLE`, `GE_RATE_CNTL_1`, `GE_RATE_CNTL_2`, `VGT_SYS_CONFIG`, `GE_PRIV_CONTROL`, `GE_STATUS`, `VGT_GS_MAX_WAVE_ID`, `GFX_PIPE_CONTROL`, `CC_GC_SHADER_ARRAY_CONFIG`, `GE2_SE_CNTL_STATUS`, `VGT_RESET_DEBUG`, `GE_SPI_IF_SAFE_REG`, `GE_PA_IF_SAFE_REG`, `PA_CL_CNTL_STATUS`, `PA_CL_ENHANCE`, `PA_CL_RESET_DEBUG`, `PA_SU_CNTL_STATUS`, and `PA_SC_FIFO_DEPTH_CNTL`.
- `gc_sqdec` shader-queue and shader-core controls: `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_RANDOM_WAVE_PRI`, `SQG_STATUS`, `SQ_FIFO_SIZES`, `SQ_DSM_CNTL`, `SQ_DSM_CNTL2`, `SP_CONFIG`, `SQ_ARB_CONFIG`, host-trap and GL1H status, indirect register access through `SQ_IND_INDEX`/`SQ_IND_DATA`, `SQ_CMD`, watchpoint address/control registers `SQ_WATCH0` through `SQ_WATCH3`, interrupt message/masking controls, and `SQC_MISC_CONFIG`.
- `gc_shsdec` shader-export/SPI/SX controls: large `SX_DEBUG_BUSY*` status masks, `SX_DEBUG_1`, SPI maximum wave ID and graphics controls, DSM controls, EDC counters, SPI busy status, CU enable masks, wavefront lifetime limit/status/debug registers, load-balancer controls, GDS credit sizing, SX export and scoreboard buffer sizes, CSQ wavefront active counters, trap screen registers for P0/P1, and small debug read aliases such as `SPIS_DEBUG_READ` and `BCI_DEBUG_READ`.
- `gc_tpdec` texture/TA/TD controls: `TD_CNTL`, `TD_STATUS`, `TD_POWER_CNTL`, `TD_CNTL2`, DSM and scratch registers, `TA_CNTL`, `TA_CNTL_AUX`, `TA_CNTL2`, `TA_STATUS`, and `TA_SCRATCH`.
- `gc_gdsdec` global data share controls: `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE`, protection fault and VM protection fault fields, EDC counters, OA DED/physical/pipe counters, and DSM controls.
- `gc_rbdec` depth-buffer/render-backend controls through the start of `DB_DEBUG5`: `DB_DEBUG`, `DB_DEBUG2`, `DB_DEBUG3`, `DB_DEBUG4`, stutter controls, DB credit/watermark/fifo/cacheline controls, last-of-burst controls, ring and memory-arbiter watermarks, `DB_DEBUG6`, `DB_EXCEPTION_CONTROL`, `DB_DEBUG7`, and partial `DB_DEBUG5`.

The chunk contains 2,188 visible `#define` lines. The generated convention is consistent: shift macros hold bit positions, while mask macros hold already-shifted bit masks with an `L` suffix.

## Control Flow

There is no runtime control flow in this chunk. Its control effect is indirect:

1. A GC 11.0.3 AMDGPU implementation file includes this header.
2. Driver code names a register field through token-pasted macros or direct mask/shift constants.
3. Register helpers use the shift and mask to encode or decode a field inside an MMIO register value.
4. The resulting read/modify/write or decode operation changes hardware state or interprets hardware status.

Because all behavior is mediated by later consumers, this chunk cannot show which fields are programmed during init, reset, power management, interrupt handling, debug collection, or fault handling.

## State And Data Effects

The chunk itself has no mutable state. The constants describe stateful hardware fields, including:

- Front-end busy, UTCL1 fault/retry/PRT status, WD/IA cache control, primitive and shader-array disable masks, GE rate control, reset debug, and PA enhancement controls.
- SQ/SQC/LDS/SPI/SX state around wave scheduling, instruction/data cache behavior, dispatch arbitration, DSM controls, watchpoints, traps, wavefront lifetime accounting, debug busy status, and EDC counters.
- TD/TA texture pipe control, scratch, status, clock/power, and auxiliary behavior fields.
- GDS protection fault reporting, VMID/client status, EDC status, OA counters, and DSM settings.
- DB depth-buffer and render-backend behavior around compression, cache and FIFO sizing, stutter control, LOB generation, memory arbitration, exception/panic handling, residency checks, HTILE/Z/stencil behavior, and debug override flags.

Many fields are status or debug fields; others are control fields whose misuse can alter scheduling, cache behavior, memory request handling, fault reporting, or depth/stencil rendering semantics.

## Dependencies

- Direct local include users found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`.
- The matching offset definitions are expected in the same generated GC 11.0.3 register family, especially `gc_11_0_3_offset.h`, because this chunk supplies fields but not register addresses.
- Consumers depend on AMDGPU MMIO/register helper macros that combine a register offset with these shift/mask definitions for read, write, and read/modify/write operations.
- The numeric values are tied to the external ASIC register specification or generator that produced the header. The generator is not visible in this chunk.
- Similar generated GC headers for adjacent IP versions may have overlapping names, but the values here are specifically the GC 11.0.3 contract.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit error in either a `__SHIFT` or `_MASK` macro can silently program the wrong bitfield or misdecode hardware status.
- Shift and mask pairs must agree. For example, a field shifted by `0x18` should have a mask covering bits 24 and above as appropriate for its width. This chunk is generated, so manual edits are high risk.
- Macro names are part of the API. Token-pasting consumers require exact register and field spelling, including suffixes such as `__SHIFT` and `_MASK`.
- Some ranges are intentionally dense debug surfaces. Static analyzers should not assume a field named `DISABLE_*`, `FORCE_*`, or `SPARE_BITS` is unused or safe to change.
- The chunk has incomplete boundary registers. It starts after earlier `IA_UTCL1_STATUS_2` shifts and ends before the rest of `DB_DEBUG5`, so chunk-local pair checks will report false incompleteness unless neighboring chunks are considered.
- Repeated status/control patterns across `SQ_WATCH*`, `SPI_WF_LIFETIME_*`, `SX_DEBUG_BUSY_*`, and DB debug registers are intentional generated regularity. Mechanical deduplication would break the macro API.
- Values are hardware contracts, not ordinary software constants. Refactoring for style, type changes, or suffix removal can change build behavior or driver semantics.

## Unresolved Cross-Chunk References

- Lines before 7507 contain the opening of `IA_UTCL1_STATUS_2`, including earlier shift definitions for fields whose masks are visible at this chunk start.
- Lines after 9883 contain the remaining `DB_DEBUG5` shift definitions, all `DB_DEBUG5` masks, later `gc_rbdec` registers, and later address blocks plus the header closing guard.
- The matching register offset header is outside this chunk; absolute MMIO addresses cannot be resolved here.
- The runtime call sites that choose when to program these fields are outside this header, primarily in GC/GFX, IMU, and GFXHUB implementation files.
- Field semantics beyond names, shifts, and masks require the ASIC register database or generated source material, which is not present in this chunk.
