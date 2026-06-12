# Chunk Research: chunk_27ac85362094_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 19846-22343

## Scope

This chunk is a generated AMD GC 10.1.0 register shift/mask header slice. It contains C preprocessor constants only: `*_SHIFT` macros define bit positions and `*_MASK` macros define raw bit masks for hardware register fields. There are no functions, structs, enums, variables, includes, or executable statements in this range.

The requested range starts in the middle of `SPI_RESOURCE_RESERVE_CU_6`, continues through several shader processor interface, command processor queue, DIDT/CAC/throttle, TCP, GDS, depth-buffer/render-backend, scissor, and color-buffer mask register groups, and ends inside `PA_SC_VPORT_SCISSOR_13_TL`.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU register access code. The visible macros follow the generated forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk contains 2,158 `#define` lines: 1,078 shift definitions and 1,080 mask definitions. The mismatch is caused by arbitrary chunk boundaries: the opening `SPI_RESOURCE_RESERVE_CU_6` shifts before `BARRIERS` are outside the range, while the trailing `PA_SC_VPORT_SCISSOR_13_TL` masks are outside the range.

Major visible groups:

- SPI resource reservation and shader controls: `SPI_RESOURCE_RESERVE_CU_6` through `_CU_15`, matching `SPI_RESOURCE_RESERVE_EN_CU_0` through `_CU_15`, plus `SPI_COMPUTE_WF_CTX_SAVE`, `SPI_ARB_CNTL_0`, `SPI_FEATURE_CTRL`, and `SPI_SHADER_RSRC_LIMIT_CTRL`.
- `gc_cpphqddec`: command processor/queue macros for HPD ROQ offsets and status, UTCL1 error reporting, MQD base/control, HQD active/VMID/persistent state, pipe/queue priority, quantum, packet queue base/read/write pointers, doorbell/control fields, IB/IQ timers, dequeue/offload/semaphore/message controls, HQ scheduler/status/control, EOP ring controls, context-save state, GDS resource state, HQD errors, AQL control, suspend/DDID/dequeue status fields.
- `gc_didtdec`: indirect DIDT index/data and auto-increment enable fields.
- `gc_gccacdec`: GC CAC aggregation/control, DIDT controls/weights, throttle controls/status, EDC controls/threshold/status/overflow/rolling delta, and CAC/SE indirect index/data/perf counter fields.
- `gc_tcpdec`: TCP watchpoint address/control registers, TCP control, UTCL0 controls/status, and performance-counter filter/filter-enable fields.
- `gc_gdspdec`: GDS VMID base/size pairs for VMIDs 0-15, GDS GWS and OA per-VMID assignments, GWS/OA reset masks, compute max wave ID, GDS enhance/restore fields, and compute/graphics/VS/PS/GS context-switch status/count fields.
- `gc_gfxdec0`: DB render/count/depth/stencil/HTILE/base-address/cache-control fields; screen/window/generic/viewport scissor fields; cliprect and edge rule fields; coherency destination base fields; texture address base fields; color target and shader output masks.

## Control Flow

There is no local control flow. These are compile-time constants only.

Expected consuming flow outside this chunk is:

1. Select a register address from the matching GC 10.1.0 address header.
2. Use these `SHIFT` and `MASK` constants with AMDGPU register helper macros or generated tables to pack field values, preserve unrelated bits during read/modify/write, or decode readback values.
3. Program shader resource reservation, command-processor queue state, GDS allocation/reset state, TCP watch/perf filters, or graphics pipeline DB/CB/scissor state depending on the selected register.

This header does not define register addresses, legal enum values, reset values, read/write permissions, ordering constraints, polling loops, or write-one-to-clear behavior.

## State And Data Effects

This chunk has no storage and changes no software or hardware state by itself. Its constants describe stateful hardware fields that consumers may use to configure or inspect GPU blocks:

- SPI fields can reserve VGPR/SGPR/LDS/wave/barrier resources per CU and enable reservations by type, queue mask, or reserve-space-only mode. Shader controls expose compute wavefront context-save behavior, arbitration, feature toggles, and resource limits.
- CP/HQD fields describe queue activation, VMID binding, persistent queue state, packet queue and indirect buffer pointers, doorbell write-pointer polling, dequeue/offload/AQL behavior, EOP handling, context-save resources, DDID pointers, and error/status reporting.
- DIDT/CAC/throttle/EDC fields describe power, current, throttling, and error-detection related control/status surfaces.
- TCP fields describe memory watchpoints, UTCL0 behavior/status, and performance counter filtering.
- GDS fields describe VMID-owned GDS/GWS/OA resources, reset masks, wave ID bounds, context-switch counters, and restore/enhancement controls.
- DB/CB/PA fields describe depth/stencil/HTILE base addresses and formats, render override behavior, cache controls, target/shader output masks, clip/scissor rectangles, edge rules, and coherency destination bases.

Incorrect masks or shifts would not be caught by the compiler but can corrupt adjacent hardware fields during register updates. Likely symptoms include queue setup failures, stuck or misreported HQD state, incorrect VMID resource ownership, broken throttling/EDC diagnostics, invalid TCP watch/perf filtering, depth/stencil corruption, incorrect scissor clipping, disabled or misrouted color outputs, or GPU hangs from malformed CP queue state.

## Dependencies

- The direct language dependency is the C preprocessor; inclusion exposes global macros to C code.
- These field macros depend on matching GC 10.1.0 register address definitions, typically in the companion generated `gc_10_1_0_d.h`-style header. This slice does not provide MMIO offsets.
- Consumers depend on AMDGPU register helper conventions that pair `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` with address macros for field extraction and update.
- Semantic correctness depends on AMD GC 10.1.0 hardware metadata. Field names provide hints, but reset defaults, valid values, side effects, access modes, and required programming sequences are not encoded here.
- Repeated per-instance families are part of the generated contract: CU reservation macros must stay aligned across CU indices, GDS VMID/GWS/OA macros must stay aligned across VMIDs 0-15, and viewport scissor macros must stay aligned across viewport indices.
- Address-block comments (`gc_cpphqddec`, `gc_didtdec`, `gc_gccacdec`, `gc_tcpdec`, `gc_gdspdec`, `gc_gfxdec0`) provide grouping only; they are comments, not machine-checked namespaces.

## Risks And Invariants

- The chunk is not self-contained. It begins after the `SPI_RESOURCE_RESERVE_CU_6` comment and after four of that register's shift definitions, and it ends before the remaining `PA_SC_VPORT_SCISSOR_13_TL` shift/mask definitions plus the corresponding bottom-right scissor register.
- Bitfield integrity is the core invariant. Each mask must match its field shift and width; many registers pack several fields into one 32-bit value, so a wrong mask can silently alter neighboring controls.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should retain their literal width and suffix. Generated helper code may rely on these exact constants for arithmetic and type promotion behavior.
- Reserved fields and reserved-register macros are still API. Consumers generally need to preserve reserved bits unless hardware documentation says a write is required.
- Some generated field names encode hardware-specific spelling and casing. Renaming for style would break downstream users even if the name appears awkward.
- Several control groups contain enable/value pairs or base/base-high pairs. Programming only one side of such a pair can produce partially applied state, such as an override value with no enable bit or a 64-bit base address with stale high bits.
- CP/HQD and MQD fields are high risk because queue programming usually has strict sequencing requirements outside this header. The masks alone do not communicate when a queue must be inactive, drained, or synchronized before a write.
- DB/CB/PA fields can affect render correctness without immediate driver failures. Bad shifts can manifest as clipped rendering, incorrect depth/stencil layout, wrong target channel masks, or cache coherency issues.

## Unresolved Cross-Chunk References

- Lines before 19846 contain the start of `SPI_RESOURCE_RESERVE_CU_6`, including its comment and `VGPR`, `SGPR`, `LDS`, and `WAVES` shift definitions.
- Earlier SPI reservation definitions for lower CU indices are outside this range, so this chunk cannot verify complete per-CU symmetry from CU 0 onward.
- Lines after 22343 contain the rest of `PA_SC_VPORT_SCISSOR_13_TL`, `PA_SC_VPORT_SCISSOR_13_BR`, and likely later viewport scissor instances. This chunk cannot verify the full viewport series.
- The include guard, file license, generation metadata, and any top-of-file comments are outside this range.
- Matching register address macros are outside this slice, so offsets, address spaces, indexed-register behavior, and broadcast/instance semantics are unresolved.
- Runtime AMDGPU call sites are outside this chunk; they are needed to determine which fields are actively used, which are read-only status, and which require specific synchronization or hardware sequencing.
- Hardware reference metadata is outside this chunk; valid field values, reset defaults, access permissions, side effects, and silicon-specific restrictions remain unresolved.
