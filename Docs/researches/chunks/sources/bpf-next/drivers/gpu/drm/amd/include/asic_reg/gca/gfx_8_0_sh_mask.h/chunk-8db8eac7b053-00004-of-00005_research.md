## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`

This chunk is a partial view of a generated-style AMD GFX 8.0 register bitfield mask header. It contains only preprocessor `#define` constants mapping hardware register fields to `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` values. The visible slice starts mid-definition (`HIFT 0xe`) and ends mid-line, so file boundaries, include guards, comments, and generator metadata are not visible.

Important symbol groups include:

- `SQ_*`: shader queue/thread tracing, wave state, instruction encodings, resource descriptors, scratch/GPR allocation, EDC counters, debug/status, interrupts, and shader instruction format fields such as `SQ_SOP2`, `SQ_VOP1`, `SQ_MUBUF_*`, `SQ_MIMG_*`, `SQ_DS_*`, `SQ_FLAT_*`.
- `SX_*`: shader export debug/busy state, clock-gating control, and performance counter selection/data fields.
- `TCC`, `TCA`, `TCP`, `TCI`, `TC_CFG_*`: texture/cache controller fields, cache policy tables, invalidation controls, watchpoints, address hashing, EDC counters, clock controls, and perf counters.
- `TA`, `TD`: texture address/data control, status, debug, perf counters, scratch, and clock-gating fields.
- `GDS_*`: global data share configuration, VMID partitioning, GWS/OA resources, atomics, protection faults, debug registers, EDC, context-switch counters, perf counters, and reset controls.
- `VGT`, `IA`, `WD`: vertex/geometry/tessellation/input assembler/work distributor draw setup, DMA/index state, shader-stage enables, streamout, tessellation parameters, GS rings, debug/status, and clock-gating fields.

There is no executable logic, types, functions, or direct includes in the visible chunk. The dependency pattern is purely textual: C code including this header can use these constants when composing or decoding MMIO register values, packet payloads, shader resource descriptors, perf counter programming, debug dumps, and hardware command fields. The paired mask/shift convention supports common register helpers such as `(value & FIELD_MASK) >> FIELD_SHIFT` or `(field << FIELD_SHIFT) & FIELD_MASK`.

Integration role: this header is ABI/binary-tooling-relevant because the constants encode hardware-visible bit layouts for GFX 8.0. Downstream driver code, diagnostics, tracing, perf tooling, or command submission setup may depend on exact numeric values. The visible instruction encoding masks are especially relevant to disassembly/trace decoding and packet/register interpretation.

Risks:

- Any incorrect mask or shift silently programs or decodes the wrong hardware bits.
- Many fields are full-width `0xffffffff`; callers must use appropriately sized unsigned types to avoid signed overflow or promotion surprises.
- Repeated register families use similar names with small differences, e.g. `*_SELECT`, `*_SELECT1`, `PERF_SEL`, `PERFCOUNTER_SELECT`, and `*_MASK_MASK`; manual edits are error-prone.
- Reserved/unused/spare fields are defined, but writing them may still be unsafe unless the consuming code knows the required hardware behavior.
- This chunk is truncated at both ends, so file-level guards and adjacent definitions cannot be verified from the prompt.

Study notes: treat this as generated hardware specification data, not hand-authored business logic. When using it, identify the register block first (`SQ`, `TCP`, `GDS`, `VGT`, etc.), then the exact register and field. Cross-check paired `_MASK` and `__SHIFT` values before encoding writes, especially for multiword structures like SQ buffer/image resources, thread trace tokens, GDS VMID/GWS resources, and VGT streamout or tessellation configuration.
