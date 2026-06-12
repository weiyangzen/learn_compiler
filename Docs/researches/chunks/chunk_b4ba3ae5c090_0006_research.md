# Chunk Research: chunk_b4ba3ae5c090_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 12534-15152

## Scope

This chunk is a generated AMDGPU GC 12.0.0 register bitfield header segment. It contains only C preprocessor definitions for hardware register fields: each register field is exposed as a `__SHIFT` macro and a matching `MASK` macro. There are no functions, structs, variables, inline helpers, include directives, or executable statements in this line range.

The chunk starts in the middle of the `CP_DDID_CNTL` macro group that began before line 12534. It then covers command processor, queue descriptor, doorbell, DMA/watchpoint, UTCL1, graphics context, privileged function, GCR, graphics user register, scratch, DMA command, indirect buffer, coherency, RLC perf counter, GRBM, VGT, and GE register field definitions. The chunk ends in the middle of `GE_GS_FAST_LAUNCH_WG_DIM_1`; the matching mask and following register groups are in the next chunk.

## APIs

The API surface is a macro namespace consumed by AMDGPU driver code and related generated register headers. Each register group follows this shape:

- A comment naming the register, such as `//CP_GFX_HQD_CNTL`.
- One or more `REGISTER__FIELD__SHIFT` constants giving the field's least significant bit.
- One or more `REGISTER__FIELD_MASK` constants giving the field's bit mask in a 32-bit register value.

Important register families visible in this chunk include:

- `CP_DDID_CNTL` and graphics/HQD DDID counters and pointers: DDID control, inflight count, write pointer, read pointer, and delta report count fields.
- `CP_GFX_HPD_*`, `CP_GFX_MQD_*`, and `CP_GFX_HQD_*`: graphics high-priority dispatch, memory queue descriptor, queue VMID, priority, quantum, ring base/read/write pointer, doorbell, dequeue, queue manager, IQ timer, HQ status/control, and MQD control fields.
- `CP_DMA_WATCH[0-3]_*` and `CP_DMA_WATCH_STAT*`: DMA watchpoint addresses, masks, control, and status fields.
- `CP_*_BUSY_HYSTERESIS*`, `CP_RB_*`, `CPG_RCIU_CAM_*`, timestamp offsets, SDMA control bits, GCR control, UTCL1 status, soft reset, and CPC graphics control fields.
- Address block `gc_gfx_cpwd_cpwd_cpphqddec`: generic `CP_HQD_*` queue descriptor fields for persistent state, PQ/IB/EOP rings, atomic preops, HQ scheduler/status, context save, GDS resources, error reporting, AQL control, suspend state, DDID pointers, and dequeue status.
- Address block `gc_gfx_cpwd_cpwd_gfxdec0`: coherency destination base fields, CP context IDs, VGT draw/DMA/tessellation/shader-stage fields, and GE IA/WD enhancement fields.
- Address block `gc_gfx_cpwd_cpwd_pfvf_cpdec`: PF/VF command processor control fields, including `CP_MEC_CNTL`, `CP_ME_CNTL`, 64 `CP_UNMAPPED_QUEUE*` slots, unmapped doorbell, and queue bank fields.
- Address block `gc_gfx_cpwd_cpwd_pfvf_grbmdec`: `GRBM_GFX_CNTL` and `GRBM_NOWHERE`.
- Address block `gc_gfx_cpwd_cpwd_pfonly_cpdec`: privileged-only fetcher/DFY control, status, address, data, and command fields.
- Address block `gc_gfx_cpwd_cpwd_pfonly_cpphqddec`: HPD MES/ROQ offsets and HPD status.
- Address block `gc_gfx_cpwd_cpwd_pfonly_gcrdec`: GCR general control, target disable, command status, spare, and PMM control fields.
- Address block `gc_gfx_cpwd_cpwd_gfxudec`: user-accessible CP EOP/fence/statistics/scratch/atomic/append/DMA/IB/coherency fields plus RLC perf, GRBM index, VGT primitive/index/draw fields, and GE primitive/subgroup/user-VGPR/stereo/VRS/fast-launch fields.

Consumers use these macros to construct register values or extract fields with the conventional pattern `(value & REGISTER__FIELD_MASK) >> REGISTER__FIELD__SHIFT`, or to insert a field with `(field << SHIFT) & MASK`. This header does not provide those helper expressions itself.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor behavior is purely declarative:

- Each macro expands to an integer constant.
- Register comments and `addressBlock` comments preserve grouping from the register database.
- Macro definitions are order-independent for normal C preprocessing, but human and generated tooling rely on their contiguous grouping by register.

The runtime control flow belongs to driver code that includes this header and writes or reads GC registers through MMIO, indirect register access, command processor programming, queue setup, or debug/status paths.

## State and Data Model

This chunk models hardware state, not C program state. The state represented by the macros includes:

- Queue/ring state: MQD base addresses, HQD active/mapped state, VMIDs, priorities, quantum scheduling, queue manager control, PQ/IB/EOP ring addresses, read/write pointers, doorbells, dequeue requests, and suspend/context-save offsets.
- Dispatch and scheduling state: high-priority dispatch status/control, IQ timers, HQ scheduler and status fields, persistent state, DMA offload/offload controls, AQL control, and DDID tracking.
- Memory and coherency state: coherency destination bases, `CP_ME_COHER_*` size/base/status fields, GCR invalidate/writeback controls, UTCL1 status and error fields, cache-policy bits, and TMZ/security-related bits in queue controls.
- Debug and diagnostics state: DMA watchpoints, DFY debug registers, scratch registers, atomic scratch operations, CP completion/sample/status fields, busy hysteresis fields, and pipe/statistics counters.
- Graphics pipeline state: VGT draw initiators, primitive/index types, tessellation distribution/configuration, shader stage enablement, streamout draw opaque state, primitive counts, GE subgroup sizing, GS throttle, VRS rate, stereo control, and user VGPR enable/data fields.
- Virtualization/partitioning state: PF/VF control blocks, unmapped queues and doorbells, GRBM broadcast/index selectors, VMID fields, and address block separation between common, PF/VF, PF-only, and user-visible decode regions.

All values are 32-bit register masks and bit positions, with `L` suffixes on masks. Address fields are commonly split into low/high registers or aligned low-register fields that start at bit 2.

## Dependencies

Direct dependencies are limited to the C preprocessor and integer constant expressions. The chunk has no local includes and no direct references to C types or functions.

Practical dependencies are external:

- The surrounding header's include guard and earlier/later macro groups are outside this chunk.
- Register address definitions are expected to come from the matching GC 12.0.0 offset header, likely in the same generated ASIC register directory.
- AMDGPU driver code depends on these masks matching GC 12.0.0 hardware register specifications exactly.
- The naming and block order depend on AMD's generated register database; manual edits are likely to be overwritten by regeneration.
- Related generated headers for other ASIC generations may define similarly named registers with different masks or field availability, so consumers must include the generation-appropriate header.

## Risks and Edge Cases

- The chunk starts and ends on partial register groups. `CP_DDID_CNTL` is incomplete at the start because its comment and first fields are before line 12534; `GE_GS_FAST_LAUNCH_WG_DIM_1` is incomplete at the end because only its shift line is visible.
- All macros are untyped numeric constants. The compiler cannot detect using a mask with the wrong register, mixing a GC 12.0.0 field into another generation's register, or shifting a caller value that exceeds the field width.
- Field insertion must be masked by consumers. If code only shifts a value without applying the corresponding mask, upper bits can corrupt adjacent fields.
- Several register families carry security, VM, cache, coherency, and queue-control semantics. Wrong masks or shifts can cause GPU hangs, memory corruption, VM faults, broken queue scheduling, incorrect coherency, or security policy violations.
- Similar names appear across graphics-specific and generic HQD blocks, for example `CP_GFX_HQD_*` and `CP_HQD_*`. They are not interchangeable despite overlapping field concepts.
- Repeated numbered registers, such as `CP_DMA_WATCH0` through `CP_DMA_WATCH3`, `SCRATCH_REG0` through `SCRATCH_REG7`, and `CP_UNMAPPED_QUEUE0` through `CP_UNMAPPED_QUEUE63`, invite copy/paste mistakes in call sites.
- Masks with reserved fields are exposed alongside active fields. Consumers should preserve or program reserved bits according to hardware documentation; the header itself does not distinguish safe writable fields from diagnostic or reserved fields beyond names such as `RESERVED`, `UNUSED`, and `RSVD`.

## Unresolved Cross-Chunk References

- The beginning of `CP_DDID_CNTL` is in the previous chunk; this chunk only includes `VMID_SEL`, `POLICY`, `MODE`, `ENABLE`, and the masks for that register.
- The completion of `GE_GS_FAST_LAUNCH_WG_DIM_1` and subsequent VGT/GE register fields are in the next chunk.
- The file-level copyright, include guard, generated-source provenance, and final `#endif` are outside this chunk.
- Register address macros are not present in this `*_sh_mask.h` slice; they must be resolved from the companion offset header and consumer code.
- Runtime meaning for many fields, especially queue scheduling, GCR/UTCL1, PF/VF, DFY, and CP DMA command fields, depends on AMDGPU driver call sites and hardware documentation outside this generated mask header.
