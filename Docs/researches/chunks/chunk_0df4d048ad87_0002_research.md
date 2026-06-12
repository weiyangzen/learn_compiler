# Chunk Research: chunk_0df4d048ad87_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`
Line range: 4700-9311

## Scope

This chunk is a generated AMD GFX 8.0 register shift/mask header slice. It contains 4,612 preprocessor `#define` constants: 2,306 `_MASK` macros and 2,306 `__SHIFT` macros. There are no C functions, structs, enums, declarations with storage, or executable statements in this range.

The range starts inside the `DB_DEBUG3` register-field definitions: line 4700 is the `SLOW_PREZ_TO_A2M_OMASK_RATE` shift, while the matching mask is immediately before the chunk at line 4699. The chunk then covers depth-buffer, render-backend, graphics-backend, RAS signature, GRBM, PA/SC/SU/CL, setup/clipper, compute, CSPRIV, and a large RLC block. It ends inside the RLC SPM performance-monitor sample-delay series: line 9311 defines only the `RLC_SPM_IA_PERFMON_SAMPLE_DELAY__PERFMON_SAMPLE_DELAY_MASK`, with its shift and reserved field definitions in the next chunk.

## APIs And Data Defined

- The public surface is preprocessor metadata named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- `_MASK` constants provide already-positioned bit masks; `__SHIFT` constants provide the least-significant bit index used to encode or extract a field.
- This file supplies field positions and masks, not register offsets. Consumers must pair it with the matching GFX 8.0 offset/header tables that define register addresses and register-list macros.
- `DB_*` definitions cover depth-buffer debug, credit, watermark, subtile, free-cacheline, FIFO-depth, clock-gating, Z-pass/occlusion count, ring-control, and read-debug registers.
- `CC_*`, `GC_USER_*`, and `GB_*` definitions cover render-backend redundancy/backend disable, graphics-backend address configuration, backend mapping, GPU ID, RB daisy-chain mapping, EDC mode, 32 `GB_TILE_MODE*` entries, and 16 `GB_MACROTILE_MODE*` entries.
- `RAS_*` definitions expose signature-control, signature-mask, and per-block signature registers for BCI, CB, DB, IA, PA, SC, SPI, SQ, SX, TA, TD, and VGT.
- `GRBM_*` definitions cover graphics register-bus manager control/status, soft reset, debug, power, clock gating, traps, scratch registers, CAM data/index, read/write error, and global plus per-SE performance counters.
- `PA_CL_*`, `PA_SU_*`, and `PA_SC_*` definitions cover primitive assembly/clipper/scan-converter state: clip controls, viewport scales/offsets, user clip planes, scissor rectangles, AA sample locations/masks, centroid priorities, raster config, line/stipple state, polygon offset, trap-screen state, perf counters, FIFO sizing, and debug/enhance controls.
- `CLIPPER_DEBUG_REG*`, `SETUP_DEBUG_REG*`, `SXIFCCG_DEBUG_REG*`, `CGTT_*`, `GPU_BIST_CONTROL`, `DEBUG_INDEX`, `DEBUG_DATA`, and `SMU_RLC_RESPONSE` provide miscellaneous debug, setup, clock-gating, BIST, and response field metadata.
- `COMPUTE_*` definitions cover compute dispatch state: program/TBA/TMA addresses, resource registers, dispatch dimensions and start/restart coordinates, thread-group IDs, user data 0-15, VMID, static thread management, scratch/tmprings, relaunch, perf/pipeline stats, and wave restore controls.
- `CSPRIV_*` definitions cover private thread-trace connection/event/thread-group fields.
- `RLC_*` definitions cover run-list/controller state: control/status/debug, safe mode, GPM thread control and microcode access, VMID mapping, power-gating and clock-gating controls, load-balancing CU masks, memory sleep, SMU/CP messaging, SERDES controls/status, scratch/log/general registers, SRM commands/status/indexed data, CSIB, SPM perfmon ring setup, and the start of SPM sample-delay fields.

## Control Flow

There is no runtime control flow in this chunk. All lines are object-like preprocessor constants.

The constants influence runtime behavior indirectly:

1. AMDGPU GFX 8.0 code includes this generated header with the corresponding offset header.
2. Register-list and field-list macros elsewhere bind a register address to the mask/shift constants defined here.
3. Runtime register helpers compose, update, or extract MMIO register fields by applying the appropriate mask and shift.
4. Hardware side effects occur only when consuming driver code reads or writes the corresponding registers.

Because this chunk is data-only, branch behavior, ordering constraints, waits, polling loops, and error handling live in the consuming driver code, not in this header range.

## State And Data Effects

- The header itself has no mutable software state and performs no hardware access.
- Consuming code uses these constants to mutate or inspect GPU hardware state in DB, CB/RB, GB, GRBM, PA, SC, SU, compute, CSPRIV, and RLC blocks.
- Many macros describe enable/reset/status/clear fields. Examples include DB process reset/debug controls, GRBM soft reset/status/error fields, PA/SC/SU debug and perf-counter controls, compute dispatch initiator/resource fields, RLC safe-mode and GPM/SRM command bits, and SPM interrupt/status/perfmon controls.
- Address/data fields are represented as full-width masks in many places, such as debug data, performance counter lows/highs, scratch registers, program addresses, user data registers, RLC log/control data, and SRM indexed data.
- Repeated indexed blocks are prominent. Tile modes `GB_TILE_MODE0-31`, macrotile modes `GB_MACROTILE_MODE0-15`, viewport/scissor state for slots 0-15, user data 0-15, clip/debug register series, per-SE GRBM counters/status, and RLC SRM index-control entries all depend on consumer code selecting the matching instance.
- The line range includes several status-style registers and hardware command fields whose semantics cannot be inferred from masks alone. Correct use depends on reset values, write-one-to-clear rules, legal encodings, and sequencing documented outside this chunk.

## Dependencies

- The include guard and file-level boilerplate are outside this slice; this chunk depends on the surrounding `GFX_8_0_SH_MASK_H` header context.
- The matching generated register-offset definitions are required to turn these field constants into MMIO accesses. This chunk only names fields and bit positions.
- Consumers are AMDGPU GFX 8.0 register programming paths under `sources/linux/drivers/gpu/drm/amd/`, especially code that builds register tables or uses generated `*_MASK`/`__SHIFT` names with `REG_SET`, `REG_GET`, `WREG32`, `RREG32`, or equivalent AMD register helpers.
- Numeric field meanings depend on the AMD ASIC register database/specification used to generate `asic_reg/gca/gfx_8_0_sh_mask.h`; enumerated legal values are not present here.
- The compute, GRBM, PA/SC/SU, DB, GB, and RLC blocks interact through hardware state. This header does not encode those runtime dependencies, but consumers must coordinate them when programming dispatch, graphics pipeline setup, power management, performance monitoring, and debug flows.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong mask or shift silently compiles but can update the wrong hardware bits.
- Every complete field should have a matching `_MASK` and `__SHIFT` pair. The chunk has balanced totals, but the requested boundaries intentionally split two fields across chunks: `DB_DEBUG3__SLOW_PREZ_TO_A2M_OMASK_RATE` at the start and `RLC_SPM_IA_PERFMON_SAMPLE_DELAY` at the end.
- Repeated register families are vulnerable to generation drift or accidental instance mismatch. Examples include `GB_TILE_MODE*`, `GB_MACROTILE_MODE*`, viewport/scissor slots, clipper/setup debug registers, GRBM per-SE counters, compute user data, and RLC SRM indexed address/data entries.
- Reserved and unused fields are explicitly defined in many registers. Consumers should preserve reserved bits unless the hardware specification requires a specific write value.
- Full-width masks such as `0xffffffff` are expected for data, address, debug, signature, counter, and scratch fields. They should not be treated as suspicious without register semantics.
- Several fields have names implying reset, force, abort, command, safe-mode, interrupt, or clock/power gating behavior. Incorrect writes can affect GPU liveness, power state, debug capture, dispatch execution, or performance-monitor collection.
- Because this is generated hardware ABI metadata, manual edits are high risk unless regenerated from the same ASIC source data and checked against the matching offset header and driver consumers.

## Unresolved Cross-Chunk References

- Lines before 4700 contain the beginning of the file and the earlier part of `DB_DEBUG3`, including the matching mask for the first visible shift at line 4700.
- Lines after 9311 contain the rest of `RLC_SPM_IA_PERFMON_SAMPLE_DELAY`, additional SPM sample-delay registers such as SC/TCC/TCA/TCP, later GFX 8.0 field families, and the closing include guard.
- This chunk cannot verify matching register-address macros because those live in the corresponding offset headers outside the requested range.
- This chunk cannot verify runtime register access patterns, sequencing, reset values, write-one-to-clear behavior, or legal field encodings; those are defined by driver consumers and AMD ASIC documentation outside the slice.
- The generator inputs that establish authoritative field names, masks, and shifts are not present in this repository slice.
