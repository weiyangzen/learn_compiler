# Chunk Research: chunk_74ef5e14a05b_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`  
Line range: 4809-7183

## Scope

This chunk is a generated AMDGPU GC 9.4.3 shader-mask/register-field header segment. It contains C preprocessor `#define` macros for register field shifts and bit masks. The range starts in the tail of an SPI block, then covers address blocks `xcd0_gc_tpdec`, `xcd0_gc_gdsdec`, `xcd0_gc_rbdec`, and the beginning of `xcd0_gc_ea_gceadec`.

There are no functions, structs, enums, inline helpers, loops, branches, or runtime statements in this chunk. The exported surface is a dense set of compile-time macros using the pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. In this line range there are 2,188 `#define` entries, mostly paired shift/mask definitions.

## APIs And Exports

- Tail SPI exports at lines 4809-4876 include `SPI_CSQ_WF_ACTIVE_COUNT_6/7`, `SPI_LB_DATA_WAVES`, per-CU wave-use counters for HSGS/VSPS/CS, debug-read data fields, and `SPI_P0/P1_TRAP_SCREEN_*` base/mask/GPR-min fields.
- `xcd0_gc_tpdec` at lines 4877-5143 exports texture data/address control fields:
  - `TD_*` macros for control, status, power control, UE/CE EDC status, DSM controls, and scratch.
  - `TA_*` macros for power control, credit/control settings, auxiliary determinism and swizzle knobs, feature controls, busy/status fields, DSM/error-injection controls, EDC status, and scratch.
- `xcd0_gc_gdsdec` at lines 5144-5435 exports Global Data Share field macros:
  - `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE2`, protection-fault and VM-protection-fault status fields.
  - EDC counters and status fields such as `GDS_EDC_CNT`, `GDS_EDC_GRBM_CNT`, `GDS_EDC_OA_DED`, `GDS_EDC_OA_PHY_CNT`, `GDS_EDC_OA_PIPE_CNT`, `GDS_UE_ERR_STATUS_*`, and `GDS_CE_ERR_STATUS_*`.
  - DSM controls, error-injection controls, and watchdog counter fields.
- `xcd0_gc_rbdec` at lines 5436-6603 exports render-backend, graphics-block, and color/depth buffer masks:
  - `DB_DEBUG` through `DB_DEBUG4` expose many depth/stencil debug, compression, cache, stall, and workaround fields.
  - `DB_CREDIT_LIMIT`, `DB_WATERMARKS`, `DB_SUBTILE_CONTROL`, `DB_FREE_CACHELINES`, FIFO depth registers, exception/ring controls, RMI cache policy, and DFSM controls expose depth-buffer scheduling and buffering fields.
  - `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `GC_USER_RB_REDUNDANCY`, and `GC_USER_RB_BACKEND_DISABLE` expose backend-disable and redundancy field layouts.
  - `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `GB_BACKEND_MAP`, `GB_GPU_ID`, and `CC_RB_DAISY_CHAIN` expose graphics-block topology, tiling, backend-map, GPU-id, and daisy-chain fields.
  - `GB_TILE_MODE0` through `GB_TILE_MODE31` and `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15` export repeated tile and macrotile field layouts.
  - `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_HW_CONTROL_3`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, and `CB_DCC_CONFIG` expose color-buffer control, cache/FIFO sizing, arbitration, and DCC configuration fields.
- `xcd0_gc_ea_gceadec` begins at line 6604 and continues through the chunk end. Visible exports cover GCEA DRAM and IO request arbitration:
  - DRAM read/write client-to-group maps for client IDs 0-31.
  - DRAM group-to-VC maps, lazy accumulation delay/threshold/timeout fields, CAM control fields, page-burst limits, priority aging, queuing, fixed priority, urgency, and priority quantum fields.
  - IO read/write client-to-group maps for client IDs 0-31, combine-flush timers/modes, group burst limits, and the start of IO read/write priority-aging definitions. The `GCEA_IO_WR_PRI_AGE` block is cut off by the chunk boundary.

These macros are the public include-time API of the chunk. Consumers include this header and combine these masks with register values, typically through AMDGPU register access helpers or generated register tables elsewhere in the driver.

## Control Flow

This chunk has no executable control flow. Its compile-time structure is:

1. Continue the SPI field definition sequence that began in a prior chunk.
2. Start `// addressBlock: xcd0_gc_tpdec` and emit TD/TA register field layouts.
3. Start `// addressBlock: xcd0_gc_gdsdec` and emit GDS register field layouts.
4. Start `// addressBlock: xcd0_gc_rbdec` and emit DB/GB/CB/RB field layouts, including large repeated tile-mode and macrotile-mode groups.
5. Start `// addressBlock: xcd0_gc_ea_gceadec` and emit GCEA DRAM/IO arbitration field layouts until the line-range boundary.

Ordering still matters for generated-header review and chunk merging. The compiler resolves macros by name, but the address-block comments and register order preserve the hardware-spec grouping and make it possible to compare this file against matching offset/default headers.

## State And Data Model

The represented state is the bit-level layout of GC 9.4.3 hardware registers. Every register field is modeled by a shift value and a mask literal:

- `__SHIFT` macros specify the least-significant bit position for a field.
- `_MASK` macros specify the occupied bits, usually as a 32-bit hexadecimal literal with an `L` suffix.
- Register names group fields by hardware unit, while field names indicate flags, counters, IDs, credits, delays, queueing controls, debug controls, EDC status, or topology parameters.

Important field families visible here:

- SPI counter and trap-screen state: active wave counts/events, local-buffer wave counters, debug-read data, trap-screen memory base low/high fields, and GPR minimums for two SPI pipes or partitions.
- TD/TA pipeline state: texture data/address credits, busy bits, power/clock control bits, determinism-disable flags, gather/swizzle feature toggles, DSM single-write and error-injection controls, EDC address/error/count fields, and scratch fields.
- GDS state: shader-array phase selection, GDS busy/status bits, protection fault identity and address fields, VM protection-fault metadata, EDC counters, OA DED/SEC tracking by ME/pipe/memory type, DSM and injection timing controls, watchdog counter fields, and UE/CE status records.
- RB/DB/CB/GB state: depth/stencil debug and workaround flags, cache/compression control fields, watermarks, FIFO depths, exception/ring controls, RMI cache policy, DFSM in-flight/watchdog/flush controls, backend disable/redundancy state, address and tiling topology, backend map/GPU ID fields, color buffer cache/FIFO sizing, memory arbitration weights, and DCC cache/combiner controls.
- GCEA state: 2-bit client-group mappings for DRAM and IO clients, group-to-virtual-channel routing, read/write lazy coalescing parameters, CAM thresholds, burst limits, priority aging coefficients, queueing/fixed/urgency priority settings, and priority quantum fields.

Several repeated families use exact shift progressions that are easy to validate mechanically: client IDs 0-31 are packed as 2-bit fields across `MAP0` and `MAP1`, group aging fields often use 3-bit slots, and tile/macrotile modes repeat the same field layout across numbered registers.

## Dependencies

This chunk depends on the wider generated header context for:

- The include guard and file-level comments, which are outside this range.
- Earlier and later macro definitions in `gc_9_4_3_sh_mask.h`; this chunk starts after prior SPI definitions and ends before the GCEA IO priority block is complete.
- Matching GC 9.4.3 offset/register-name headers in the same AMDGPU ASIC register tree. This file defines field positions only; it does not define register addresses.
- Downstream AMDGPU code that expects these macro names to match hardware register tables exactly. Typical consumers use masks and shifts to compose or decode MMIO register values.
- The generated naming convention shared by other ASIC versions under `drivers/gpu/drm/amd/include/asic_reg/gc/`.

There are no local `#include` directives or direct C symbol dependencies inside this line range.

## Risks And Fragility

- This file is almost certainly generated from hardware register specifications. Manual edits to one mask or shift can silently corrupt register programming or status decoding without a type-system error.
- Shift/mask pairs must agree. A wrong mask width or shifted position can pass preprocessing but cause field extraction or insertion bugs at runtime.
- Repeated blocks are copy/paste-sensitive. Examples include `GB_TILE_MODE0-31`, `GB_MACROTILE_MODE0-15`, GCEA client maps, DRAM-vs-IO arbitration blocks, and read-vs-write priority blocks.
- Some fields cover high or reserved bits, such as `UNUSED` or `RESERVED` masks. Consumers may rely on these masks for preserving or clearing reserved bits; generator drift could change write safety.
- The chunk contains many debug, workaround, determinism, power, EDC, and error-injection controls. Incorrectly named or shifted fields could affect performance tuning, error reporting, or diagnostics rather than producing immediate compile failures.
- Address-block comments are nonsemantic to the preprocessor but important for maintainability and for aligning with offset/default files. Moving macros across comments can confuse review and generated-diff workflows.
- The line-range boundary cuts through a register family. A merged report must not treat the visible `GCEA_IO_WR_PRI_AGE` definitions as the complete GCEA IO priority section.

## Unresolved Cross-Chunk References

- The beginning of the SPI sequence is in an earlier chunk. This report sees the tail of `SPI_CSQ_WF_ACTIVE_COUNT_6` and the complete `SPI_CSQ_WF_ACTIVE_COUNT_7`, but not the earlier active-count registers.
- The header guard, license/banner, and top-level generation metadata are outside this chunk.
- The `GCEA_IO_WR_PRI_AGE` block continues after line 7183. Later chunks are needed for the remaining masks and any following `GCEA_IO_*` priority/queueing/urgency/quantum fields.
- Matching register address macros and default-value macros are outside this file/range. Full interpretation requires corresponding `gc_9_4_3_offset.h`, other GC 9.4.3 generated headers, and AMDGPU call sites that read or write these fields.
- Whole-file merge should verify that every `__SHIFT` macro visible here has the expected matching `_MASK` macro, especially at the start and end chunk boundaries where register blocks are split.
