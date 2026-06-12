# Chunk Research: chunk_4ad79d0e95c2_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 1-2406

## Scope

This chunk is the opening slice of the generated AMD GC 9.2.1 shift/mask header. It contains the AMD MIT-style license, opens the `_gc_9_2_1_SH_MASK_HEADER` include guard, and defines bitfield constants for early graphics-core register address blocks.

The range is declarative preprocessor data only. There are no functions, structs, enums, variables, executable statements, branches, loops, or inline helpers. Lines 1-2406 contain 2,175 `#define` directives: one include-guard definition, 1,093 `__SHIFT` macros, and 1,081 `_MASK` macros. The shift/mask count is intentionally unbalanced because the chunk ends in the middle of `SQC_DSM_CNTL2B`, before its remaining mask definitions.

Visible address blocks are:

- `gc_grbmdec` from line 25: GRBM control, global and per-shader-engine status, soft reset, read/write/IOV/RSMU error reporting, trap windows, power controls, UTCL2 invalidation ranges, fence ranges, `GRBM_GFX_CNTL`, and scratch registers.
- `gc_cpdec` from line 463: command processor CPC/CPF/CP status, busy and stalled-state diagnostics, MEC/ME control, scratch/index/data registers, header dumps, counters, ring read pointers, queue thresholds, queue availability, command index/data, ROQ/STQ/MEQ state, and CE queue state.
- `gc_padec` from line 1197: VGT/IA/WD/PA control and status, primitive and shader-array configuration, VGT DMA controls, cache invalidation, UTCL1 controls/status, PA CL/SU/SC controls, binner event mapping, binner performance thresholds, FIFO sizing, PA enhancement/chicken controls, DSM, and tile steering.
- `gc_sqdec` from line 1932: SQ/SQC/LDS configuration, random wave priority, SQ credits/FIFO sizing, DSM/error-injection controls, runtime/shared-memory setup, shader-rate configuration, interrupt controls, UTCL1 controls/status, shader trap base/memory addresses, and SQC DSM/error-injection controls through the start of `SQC_DSM_CNTL2B`.

## API Surface

The public interface exported by this chunk is a large macro namespace with the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants provide field bit positions and masks for 32-bit GC 9.2.1 hardware registers. They are intended to be paired with companion register-offset macros, normally from the matching generated GC 9.2.1 offset/address header, and with AMDGPU register helpers such as field set/get or read-modify-write helpers.

Important visible macro groups include:

- GRBM status and control fields such as `GRBM_STATUS__GUI_ACTIVE_MASK`, per-SE busy/clean fields, `GRBM_STATUS2` CP/RLC/TC/UTCL2 busy and request-pending fields, `GRBM_SOFT_RESET` reset bits, `GRBM_READ_ERROR`, `GRBM_WRITE_ERROR`, `GRBM_IOV_ERROR`, and `GRBM_GFX_CNTL` pipe/ME/VMID/queue selection fields.
- CP diagnostics and control fields for `CP_CPC_STATUS`, `CP_CPC_BUSY_STAT`, `CP_CPF_STATUS`, `CP_CPF_BUSY_STAT`, `CP_STALLED_STAT1/2/3`, `CP_BUSY_STAT`, `CP_STAT`, `CP_MEC_CNTL`, `CP_ME_CNTL`, instruction pointers, GRBM free counts, ring pointers, ROQ/STQ/MEQ thresholds and availability, and CE queue statistics.
- PA/VGT/WD/IA fields for DMA FIFO depths, VGT cache invalidation policy, VGT/IA/WD busy states, UTCL1 invalidation and fault behavior, shader-array/user primitive configuration, binner event selection, binner thresholds, SC FIFO sizing, and PA enhancement/override controls.
- SQ/SQC fields for shader-core configuration, cache configuration, LDS config, wave priority, register credits, FIFO sizes, SQ and SQC DSM/error-injection controls, shared-memory bases and policy, shader-rate config, interrupt auto-mask/message behavior, UTCL1 controls/status, and shader trap address registers.

The header does not define register addresses, reset values, legal enumerations, access permissions, sequencing rules, polling timeouts, or power-domain requirements. Field names carry most semantic information.

## Control Flow

There is no software control flow in this chunk. Runtime behavior is supplied by code that includes the header, selects a matching MMIO register address, composes or extracts fields with these constants, and performs hardware reads or writes.

The implied usage flow is:

1. Include a GC 9.2.1 register offset header and this shift/mask header through a chip-specific include path.
2. Read a 32-bit register value or start from a desired write value.
3. Use a field's `_MASK` to isolate or preserve bits and its `__SHIFT` to position or decode field values.
4. Write the composed register value or test status/error bits in polling and diagnostic paths.

Within the generated data, the structural flow is by hardware block rather than algorithm. The chunk moves from global graphics register-bus management, to command processor, to primitive assembler/front-end controls, then into shader queue controls.

## State And Side Effects

The macros themselves have no storage, runtime state, or side effects. They only populate the C preprocessor namespace.

When consumed by driver code, the fields describe hardware-visible state, including:

- Global graphics idleness and liveness: `GUI_ACTIVE`, CP/CPF/CPC/CPG/CPAXI busy bits, RLC busy/request bits, TC/TCC/UTCL2/EA/RMI busy bits, and per-SE PA/VGT/SPI/SX/TA/SC/DB/CB busy or clean state.
- Reset and power state: GRBM soft reset bits for CP/RLC/GFX/CPF/CPC/CPG/CAC/CPAXI/EA, GRBM power request/response controls, halt controls, and clock-enable delay controls.
- Error and virtualization state: read/write/IOV/RSMU error address, requester, VF/VFID/VMID, ME/pipe, and error-valid fields.
- Command processor state: MEC/ME halt, step, reset, and icache invalidation controls; CPC/CPF/CP busy and stalled diagnostics; queue, ring, ROQ/STQ/MEQ/CEQ pointers, thresholds, free counts, and availability; header/instruction-pointer dumps; and scratch/counter state.
- Front-end graphics state: VGT/IA/WD busy status, primitive configuration, DMA/fetch FIFO depths, cache invalidation behavior, shader-array configuration, binner event mapping, binner thresholds, PA/SC enhancement controls, FIFO sizing, and UTCL1 invalidation/fault controls.
- Shader-core state: SQ/SQC configuration, LDS settings, wave priority, register credits, FIFO sizes, runtime/shared-memory mode, shader-rate configuration, interrupts, UTCL1 controls/status, shader trap address registers, and DSM/error-injection controls for SQ and SQC arrays.

Many visible fields are writable controls or debug overrides. Others are read-only or status-like by name, but this header does not encode access mode. Consumers must rely on the hardware specification and surrounding driver sequences for whether a field can be written, needs read-modify-write preservation, has write-one-to-clear behavior, or is safe only while the block is idle.

## Dependencies

This visible range has no local `#include` directives. It depends on:

- The rest of `gc_9_2_1_sh_mask.h` for the final portion of the `gc_sqdec` block, later address blocks, and the closing include guard.
- The matching GC 9.2.1 register offset/address header for actual MMIO register numbers. This file provides field positions and masks only.
- AMDGPU register helper macros and register accessors that know how to combine register names, field names, masks, and shifts.
- Chip-specific include aggregation. In this tree, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h` includes this header for Vega12/GC 9.2.1 register definitions.
- Hardware documentation or generated register databases for field legality, reset values, access type, reserved-bit behavior, and required sequencing.

The macro names are not namespaced beyond the register/field spelling. Other ASIC versions define many of the same macro names with version-specific values, so build units must include the correct chip header set and avoid mixing incompatible generated GC families in one preprocessor namespace.

## Risks And Invariants

- The chunk boundary is not semantic. Line 2406 stops after early `SQC_DSM_CNTL2B` masks; the remaining masks for that register start in the next chunk.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must come from the same register and same ASIC-generation header.
- Similar register names represent different hardware paths. Examples include global `GRBM_STATUS` versus per-SE `GRBM_STATUS_SE*`, `CP_CPC_*` versus `CP_CPF_*`, `CP_ROQ_*` versus `CP_CE_ROQ_*`, and PA/IA/WD/VGT UTCL1 controls.
- Busy/status fields and control fields often share similar block prefixes. Confusing a status mask with a control mask can compile cleanly but target the wrong bit.
- Error-report registers expose packed requester, VMID/VFID, address, and error-valid fields. Incorrect masks would corrupt diagnostics and can mislead fault handling.
- Reset, halt, step, cache-invalidation, DSM, UTCL1 invalidation, and error-injection fields are sensitive hardware controls. This header does not encode required idle checks or ordering.
- Several fields are named `RESERVED_*`, `SPARE`, or `RSVD`. The presence of generated masks does not make those bits safe for software writes.
- High-bit masks use `L` suffix constants such as `0x80000000L`. Consumers should preserve the intended 32-bit unsigned MMIO semantics when complementing, shifting, or combining these masks.
- The generated regularity is an invariant. Manual edits risk desynchronizing this header from the ASIC register database and from companion offset headers.

## Unresolved Cross-Chunk References

- The next chunk is required to complete `SQC_DSM_CNTL2B`, beginning with the remaining masks after `SQC_DSM_CNTL2B__INST_MISS_FIFO_SELECT_INJECT_DELAY_MASK`.
- Later chunks are required for the rest of `gc_sqdec`, any following GC address blocks, and the final `#endif` for `_gc_9_2_1_SH_MASK_HEADER`.
- Companion GC 9.2.1 offset/address headers are required to map each visible register name to an MMIO address.
- Runtime call sites are required to identify which visible fields are actively programmed, which are diagnostic-only, which require read-modify-write preservation, and which require idle/power/reset sequencing.
- Hardware documentation or the register generator source is required to resolve access modes, reserved-bit values, reset defaults, legal enumerations, interrupt-clear semantics, and DSM/error-injection safety rules.
