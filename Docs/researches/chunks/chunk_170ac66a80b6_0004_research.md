# Chunk Research: chunk_170ac66a80b6_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 7652-10061

## Scope

This chunk is a generated AMD GC 10.3.0 register field mask/shift header region. It contains preprocessor constants only: `#define` symbols for bit shifts and bit masks, grouped by register comments and address-block comments. There are no C functions, structs, enums, storage definitions, or executable statements in this range.

The chunk starts inside the tail of `PA_SC_BINNER_EVENT_CNTL_3` and ends inside `CB_HW_CONTROL_4`. Full register interpretation therefore depends on neighboring chunks for the missing leading and trailing fields.

## APIs and Exposed Symbols

The public API surface is the macro namespace exported by this header. Each register field normally has two symbols:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field in a 32-bit register value.

Major groups visible in this chunk:

- PA/SC and PH binner/scanner controls: `PA_SC_BINNER_TIMEOUT_COUNTER`, `PA_SC_BINNER_PERF_CNTL_0..3`, `PA_SC_ENHANCE`, `PA_SC_ENHANCE_1`, `PA_SC_ENHANCE_2`, `PA_SC_ENHANCE_3`, `PA_SC_BINNER_CNTL_OVERRIDE`, `PA_SC_PBB_OVERRIDE_FLAG`, `PA_PH_INTERFACE_FIFO_SIZE`, `PA_PH_ENHANCE`, `PA_SC_BC_WAVE_BREAK`, `PA_SC_FIFO_SIZE`, `PA_SC_IF_FIFO_SIZE`, `PA_SC_PKR_WAVE_TABLE_CNTL`, `PA_SIDEBAND_REQUEST_DELAYS`, `PA_SC_DSM_CNTL`, and `PA_SC_TILE_STEERING_CREST_OVERRIDE`.
- `addressBlock: gc_sqdec`: shader queue and scalar cache registers including `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_DSM_CNTL`, `SQ_DSM_CNTL2`, `SQG_UTCL0_CNTL1/2`, `SQG_UTCL0_STATUS`, `SQ_INTERRUPT_*`, `SQ_WATCH0..3_*`, `SQ_THREAD_TRACE_*`, `SQ_IND_*`, `SQ_CMD`, `SQ_TIME_*`, `SQ_LB_*`, `SQ_EDC_*`, `SQ_WREXEC_*`, and `SQC_ICACHE/DCACHE_UTCL0_*`.
- `addressBlock: gc_shsdec`: shader export/interpolator and SPI controls including `SX_DEBUG_1`, `SPI_PS_MAX_WAVE_ID`, `SPI_START_PHASE`, `SPI_GFX_CNTL`, `SPI_DSM_CNTL*`, `SPI_CONFIG_CNTL*`, `SPI_WAVE_LIMIT_CNTL`, `SPI_WF_LIFETIME_*`, `SPI_LB_*`, `SPI_GDS_CREDITS`, `SPI_SX_*`, `SPI_CSQ_WF_ACTIVE_*`, and `SPI_P0/P1_TRAP_SCREEN_*`.
- `addressBlock: gc_tpdec`: texture/TA/TD registers including `TD_STATUS`, `TD_DSM_CNTL*`, `TD_SCRATCH`, `TA_CNTL`, `TA_RESERVED_010C`, `TA_STATUS`, and `TA_SCRATCH`.
- `addressBlock: gc_gdsdec`: global data share configuration, status, protection-fault, EDC, DSM, and watchdog registers including `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE`, `GDS_PROTECTION_FAULT`, `GDS_VM_PROTECTION_FAULT`, `GDS_EDC_*`, `GDS_DSM_CNTL*`, and `GDS_WD_GDS_CSB`.
- `addressBlock: gc_rbdec`: depth/color backend and graphics-bus controls including `DB_DEBUG*`, `DB_*_STUTTER_CONTROL`, `DB_CREDIT_LIMIT`, `DB_WATERMARKS`, `DB_SUBTILE_CONTROL`, `DB_FIFO_DEPTH*`, `DB_LAST_OF_BURST_CONFIG`, `DB_RING_CONTROL`, `DB_RMI_BC_GL2_CACHE_CONTROL`, `DB_EXCEPTION_CONTROL`, `DB_DFSM_*`, `DB_FGCG_*`, `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `GB_ADDR_CONFIG`, `GB_BACKEND_MAP`, `GB_GPU_ID`, `CC_RB_DAISY_CHAIN`, `GB_ADDR_CONFIG_READ`, and partial `CB_HW_CONTROL_4`.

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor exposes constant definitions to downstream driver code. Effective control flow is indirect: other compilation units include this header, select register fields by macro name, and use shifts/masks to compose MMIO register values or decode register reads.

The only ordering signal is the file organization:

- PA/SC register definitions continue from a preceding chunk.
- The chunk then transitions through `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, and `gc_rbdec` address-block comments.
- The range ends before the complete `CB_HW_CONTROL_4` definition is visible.

## State and Data Model

No mutable state is allocated here. State represented by the macros is hardware register state in the AMD GPU graphics core. The macro values describe 32-bit register fields such as:

- enable/disable feature bits for clock gating, arbitration, wave breaking, cache behavior, stutter behavior, and debug behaviors;
- counters and thresholds for binner performance, wave lifetime, load-balancer counters, EDC counts, FIFO depths, watermarks, and watchdogs;
- fault/status fields for UTCL0, GDS protection faults, VM protection faults, TA status, and depth backend debug status;
- address and mask fields for watchpoints, thread-trace buffers, shader trap-screen base/mask registers, GB/RB topology, and backend mapping.

All constants are integer literal masks or shifts. Masks use an `L` suffix and are intended for bitwise operations against register-sized values.

## Dependencies

Direct dependencies are minimal because this chunk is macro-only:

- It depends on inclusion by C/C++ source or header files that need GC 10.3.0 register field definitions.
- It must stay synchronized with companion generated register offset headers, especially the corresponding `gc_10_3_0_offset.h` or similar files that define register addresses.
- It depends on stable naming conventions shared by AMDGPU helper macros and register-access code: callers typically combine offset symbols with these `__SHIFT` and `_MASK` symbols.
- Semantic correctness depends on AMD GC 10.3.0 hardware documentation or the generator source used to produce this header.

## Risks

- Because the file is generated-style data, manual edits risk silently corrupting hardware programming. A wrong mask or shift can make downstream register writes touch unrelated bits.
- The chunk has many reserved or unused fields (`RSVD`, `RESERVED`, `UNUSED`, spare fields). Driver code should avoid relying on these unless hardware documentation explicitly allows it.
- Several registers expose debug, DSM/error-injection, EDC, cache/TLB invalidation, and clock-gating controls. Misuse by downstream code can affect stability, fault handling, performance, or diagnostics.
- Some masks cover full 32-bit ranges, for example threshold/counter/data fields. Callers must use appropriately sized unsigned operations to avoid sign-extension or truncation surprises.
- Repeated register families such as `SQ_WATCH0..3`, `SPI_WF_LIFETIME_*`, `DB_DEBUG*`, and UTCL0 cache controls invite copy/paste errors in callers because fields are structurally similar but semantically tied to different hardware blocks.
- The start and end boundaries split register definitions, so chunk-local analysis cannot validate completeness for `PA_SC_BINNER_EVENT_CNTL_3` or `CB_HW_CONTROL_4`.

## Unresolved Cross-Chunk References

- Lines before 7652 contain the `PA_SC_BINNER_EVENT_CNTL_3` comment and earlier fields. This chunk only includes the final masks for `ENABLE_NGG_PIPELINE`, `ENABLE_LEGACY_PIPELINE`, and `DRAW_DONE`.
- Line 10062, just outside this chunk, contains `CB_HW_CONTROL_4__FC_QSB_FIFO_DEPTH_MASK`; the matching shift is visible at line 10044, but its mask is outside the requested range.
- Register offsets and actual read/write sites are not present in this chunk. Consumers must be found in other AMDGPU source files and companion offset headers.
- Address-block comments identify `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, and `gc_rbdec`, but this chunk does not define the block base addresses.
- Hardware reset defaults, access permissions, side effects, and valid enum values are not encoded by these macros and must come from hardware documentation or generator metadata.
