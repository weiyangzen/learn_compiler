# Chunk Research: chunk_f3d19500cd16_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 4818-7183

## Scope

This chunk is a generated AMD GPU GC 9.0 register shift/mask header slice. It contains 2,187 `#define` constants and 171 `//` grouping comments. There are no functions, structs, executable statements, include directives, or local preprocessor conditionals in this range.

The chunk starts inside `GDS_EDC_OA_DED`: the first field shift, `GDS_EDC_OA_DED__ME0_GFXHP3D_PIX_DED__SHIFT`, is on line 4817 in the previous chunk, while this chunk begins at the second shift field. The chunk ends inside `VM_CONTEXT4_CNTL` after `PDE0_PROTECTION_FAULT_ENABLE_INTERRUPT__SHIFT`; the remaining shifts and all masks for that register continue after line 7183.

Visible address blocks are `gc_rbdec`, `gc_rmi_rmidec`, `gc_utcl2_atcl2dec`, `gc_utcl2_vml2pfdec`, and `gc_utcl2_vml2vcdec`. The pre-`gc_rbdec` lines complete GDS error/reporting and DSM controls from the prior address-block context.

## APIs And Data Contract

The exported API is a large set of C preprocessor constants for bitfield packing and extraction:

- `REGISTER__FIELD__SHIFT` gives the bit offset of `FIELD`.
- `REGISTER__FIELD_MASK` gives the already-positioned mask of `FIELD`.

Consumers are expected to combine these names through AMD register helper macros that token-paste register and field names, such as `REG_SET_FIELD`, `REG_GET_FIELD`, `REG_SET`, `REG_GET`, `SOC15_REG_FIELD_SHIFT`, or related generated-register helpers elsewhere in the driver. This chunk defines only field layout; paired address headers or register-index definitions provide the actual MMIO/indirect register addresses.

Representative fields include `DB_DEBUG__DEBUG_DEPTH_COMPRESS_DISABLE_MASK`, `GB_ADDR_CONFIG__NUM_PIPES_MASK`, `CB_HW_CONTROL__CM_CACHE_EVICT_POINT_MASK`, `RMI_GENERAL_STATUS__GENERAL_RMI_ERRORS_COMBINED_MASK`, `ATC_L2_CNTL__CACHE_INVALIDATE_MODE_MASK`, `VM_L2_PROTECTION_FAULT_STATUS__VMID_MASK`, and `VM_CONTEXT0_CNTL__ENABLE_CONTEXT_MASK`.

## Register Families Covered

The opening GDS portion covers on-chip global data share diagnostics and error injection:

- `GDS_EDC_OA_DED`, `GDS_EDC_OA_PHY_CNT`, and `GDS_EDC_OA_PIPE_CNT` expose SEC/DED counters or flags for ME, pipe, command RAM, data RAM, and pipe memory paths.
- `GDS_DSM_CNTL` and `GDS_DSM_CNTL2` expose DSM/irritator selection, single-write enables, error-injection enables, delay selection, and injection delay.
- `GDS_WD_GDS_CSB` exposes a watchdog counter field.

The `gc_rbdec` block is the largest visible block and covers depth buffer, render backend, graphics backend addressing, tile modes, color buffer hardware control, and render-backend redundancy:

- `DB_DEBUG`, `DB_DEBUG2`, `DB_DEBUG3`, and `DB_DEBUG4` define debug and disable knobs for depth/stencil compression, HiZ/HiS, fast Z/stencil paths, viewport optimization, cache behavior, quad/coherency behavior, clock/power debug paths, metadata handling, and surface synchronization.
- `DB_CREDIT_LIMIT`, `DB_WATERMARKS`, `DB_SUBTILE_CONTROL`, `DB_FREE_CACHELINES`, `DB_FIFO_DEPTH*`, `DB_MEM_ARB_WATERMARKS`, `DB_RMI_CACHE_POLICY`, and `DB_DFSM_*` define credits, watermarks, FIFO/cache depths, cache policy, watchdog, tiles/primitives in flight, and DFSM flush controls.
- `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `GC_USER_RB_REDUNDANCY`, and `GC_USER_RB_BACKEND_DISABLE` define render-backend disable and redundancy fields.
- `GB_ADDR_CONFIG` and `GB_ADDR_CONFIG_READ` describe graphics-backend memory address decomposition fields such as pipe, bank, shader engine, RB, and tile dimensions.
- `GB_TILE_MODE0` through `GB_TILE_MODE31` and `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15` define repeated tile/macro-tile mode field layouts.
- `CB_HW_CONTROL*`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, and `CB_DCC_CONFIG` define color buffer cache eviction, blending/resolve optimization disables, arbitration weights, FIFO depths, DCC cache tags, and overwrite-combiner controls.

The `gc_rmi_rmidec` block covers RMI control, status, crossbar, UTCL1, scoreboard, clock, XNACK, and spare fields:

- `RMI_GENERAL_CNTL*` define burst, VMID bypass, XBAR mux, RB harvest, loopback, policy override, and error-mask fields.
- `RMI_GENERAL_STATUS` and `RMI_SUBBLOCK_STATUS*` expose combined error, busy, FIFO usage, underflow/overflow, and in-flight counters.
- `RMI_XBAR_CONFIG`, `RMI_XBAR_ARBITER_CONFIG`, and `RMI_XBAR_ARBITER_CONFIG_1` define mux overrides, arbiter modes, stall timers, round-robin weights, and RB read/write arbitration.
- `RMI_DEMUX_CNTL`, `RMI_UTCL1_CNTL1`, `RMI_UTCL1_CNTL2`, `RMI_UTC_UNIT_CONFIG`, `RMI_TCIW_FORMATTER*`, and `RMI_SCOREBOARD_*` define demux arbitration, UTCL1 queue/request behavior, TCIW formatting, scoreboard flush/invalidations, and VMID invalidation status.
- `RMI_UTC_XNACK_N_MISC_CNTL`, `RMI_UTCL1_STATUS`, `RMI_XNACK_DEBUG`, `RMI_CLOCK_CNTRL`, and `RMI_SPARE*` cover retry/XNACK, fault/retry/PRT detection, dynamic clock masks, and spare/debug bits.

The `gc_utcl2_atcl2dec` block covers ATC L2 translation-cache behavior:

- `ATC_L2_CNTL*` fields define translation read/write request counts, invalidate modes, default-page behavior, bank selection, cache update modes, VMID modes, wildcard references, ATS request credit, and invalidation delay.
- `ATC_L2_CACHE_DATA*` describe cache-entry valid bits, cached attributes, virtual page address high/low parts, and physical page address.
- `ATC_L2_STATUS*`, `ATC_L2_MISC_CG`, `ATC_L2_MEM_POWER_LS`, and `ATC_L2_CGTT_CLK_CTRL` expose busy/parity status, clock gating, memory light-sleep timing, and clock-control override fields.

The `gc_utcl2_vml2pfdec` block covers VM L2 cache, invalidation, protection faults, dummy-page faults, parity, ECC, and identity aperture fields:

- `VM_L2_CNTL*` fields define L2 cache enablement, fragment processing, endian swap modes, PDE/PTE cache behavior, split modes, queue sizing, identity access, invalidate modes, bank selection, cache update modes, force-miss toggles, partition counts, and MM active transaction limits.
- `VM_L2_STATUS`, `VM_DUMMY_PAGE_FAULT_*`, and `VM_L2_PROTECTION_FAULT_*` expose busy flags, page-fault controls, captured logical/physical fault addresses, fault status metadata, retry/no-retry fault interrupt controls, crash controls, and default physical page addresses.
- `VM_L2_CONTEXT1_IDENTITY_APERTURE_*` and `VM_L2_CONTEXT_IDENTITY_PHYSICAL_OFFSET_*` define logical page range and physical offset halves for identity mapping.
- `VM_L2_MM_GROUP_RT_CLASSES`, `VM_L2_BANK_SELECT_RESERVED_CID*`, `VM_L2_CACHE_PARITY_CNTL`, `VM_L2_*ECC_*`, and `VM_L2_CGTT_CLK_CTRL` define MM real-time class bits, reserved client-id bank selection, parity enable/force fields, ECC indices/counts, and clock-control fields.

The `gc_utcl2_vml2vcdec` block begins context-control metadata for `VM_CONTEXT0_CNTL` through the start of `VM_CONTEXT4_CNTL`. Contexts 0-3 are complete in this chunk; context 4 is partial. Each complete context-control group has the same layout: context enable, page table depth/block size, retry behavior, and per-fault interrupt/default controls for range, dummy page, PDE0, valid, read, write, and execute protection faults.

## Control Flow

There is no local control flow. Runtime behavior appears when other driver code includes this header and uses these constants to construct register read, write, or read-modify-write operations.

The typical external flow is:

1. Driver code selects a GC 9.0 hardware register address from a paired address header.
2. A register helper expands a register/field token into the `__SHIFT` and `_MASK` constants from this file.
3. The helper inserts or extracts a value using the mask and shift.
4. Hardware observes the resulting register write or returns status/counter bits on read.

Sequencing rules for cache invalidation, fault clearing, power/clock gating, parity/ECC injection, render-backend disable, tile-mode programming, or VM context enablement are not encoded here. Those rules must come from consumer code and hardware documentation.

## State And Semantics

This chunk describes hardware register state rather than software-owned state. Each macro maps a named register field to bit positions in a 32-bit register value, generally using `0x...L` masks.

Semantically important field classes visible in this chunk include:

- Debug and disable flags, especially in `DB_DEBUG*`, `CB_HW_CONTROL*`, and `VM_L2_CNTL*`, where setting a bit may bypass optimizations, force misses, change cache behavior, or disable synchronization paths.
- Counter and status fields, such as GDS EDC counters, RMI FIFO usage/busy/error fields, VM L2 ECC counters, and protection-fault status metadata.
- Address decomposition and tiling fields, including `GB_ADDR_CONFIG*`, `GB_TILE_MODE*`, and `GB_MACROTILE_MODE*`, which affect memory layout interpretation.
- Fault-control fields, including VM context per-fault interrupt/default bits and VM L2 protection-fault clear, retry, crash, default-address, and captured-address fields.
- Clock/power/light-sleep fields in ATC L2, VM L2, and RMI clock control.
- Spare/reserved fields that may be intended for bring-up, debug, or generated compatibility but are not self-describing.

The mask/shift pairs are a strict contract. For example, a multi-bit field such as `VM_L2_PROTECTION_FAULT_STATUS__CID_MASK` must be paired with its matching shift, and callers must avoid supplying values wider than the mask permits unless helper macros deliberately truncate.

## Dependencies

This chunk depends on the rest of `gc_9_0_sh_mask.h` for the file-level include guard, earlier and later register groups, and complete macro families that cross chunk boundaries. It also depends on generated GC 9.0 register address headers for the matching register offsets or indices; this file does not define `mm*`, `ix*`, or base-address constants.

Likely consumers are AMDGPU GC/GFX, VM, GDS, RMI, DB, CB, and register access code using generated ASIC register names. The naming convention matches AMD GPU helpers that assemble identifiers in the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms, so textual consistency is as important as numeric correctness.

The visible fields also depend on hardware semantics not present in the header: whether a field is read-only, write-only, write-one-to-clear, sticky, self-clearing, protected by reset sequencing, or safe to modify while the block is active cannot be determined from this chunk alone.

## Risks And Edge Cases

- The range starts after the first `GDS_EDC_OA_DED` shift field, so a chunk-local reader sees an incomplete register group unless the previous chunk is consulted.
- The range ends before `VM_CONTEXT4_CNTL` is complete, so context 4 appears to have only early shift definitions here. Its remaining shifts and all masks are in the next chunk.
- Generated bitfield headers are brittle under manual edits. A typo in a name breaks token-pasting helper expansion; a typo in a mask or shift can silently corrupt adjacent hardware fields.
- Some field names include `MASK` as part of the hardware field name, producing macros such as `RMI_GENERAL_CNTL__SKID_FIFO_0_OVERFLOW_ERROR_MASK_MASK`. Consumers must distinguish the generated field name from the final `_MASK` suffix.
- Several controls can disable caches, synchronization, fast paths, compression, parity checks, or backend units. Incorrect writes may cause severe performance loss, rendering errors, fault storms, hangs, or recovery paths.
- Fault-clear and fault-enable fields in `VM_L2_PROTECTION_FAULT_CNTL` and `VM_CONTEXT*_CNTL` likely require careful ordering with status reads and address capture. This header does not encode ordering.
- Full-width masks such as `0xFFFFFFFFL` for address halves or client-id masks require callers to manage 64-bit address composition externally.
- Repeated register families, especially `GB_TILE_MODE0-31`, `GB_MACROTILE_MODE0-15`, and `VM_CONTEXT0-4`, are easy to update inconsistently if generated output is hand-modified.
- Reserved/spare fields are visible and writable by name, but their safe values are not documented here.

## Unresolved Cross-Chunk References

- Previous chunk: `GDS_EDC_OA_DED__ME0_GFXHP3D_PIX_DED__SHIFT` and the `GDS_EDC_OA_DED` group start are immediately before line 4818.
- Previous chunk or earlier file context: the active address block for the opening GDS definitions is not introduced inside this line range.
- Next chunk: `VM_CONTEXT4_CNTL` continues after line 7183 with the remaining protection-fault shift fields and the corresponding masks.
- Next chunk likely continues the `VM_CONTEXT*_CNTL` repeated family for later VM contexts, so the full context-control coverage cannot be inferred from this chunk alone.
- Paired address/register-index definitions are outside this chunk, so the physical register locations for all fields remain unresolved here.
- Runtime consumers and programming sequences for DB/CB/RB, RMI, ATC L2, VM L2, and VM context controls are outside this chunk; this report can identify field metadata but cannot prove safe ordering or side effects.
