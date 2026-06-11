## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

Partial view of an AMDGPU generated register bitfield header for GC 11.0.0 hardware. This chunk contains `#define` constants for register field shifts and masks, used by driver code to compose, update, and decode 32-bit GPU MMIO/register values without hard-coded bit arithmetic.

Purpose and integration role: the file is ABI/binary-tooling-relevant hardware description data. It does not implement behavior itself; it supplies stable symbolic names for register layouts consumed by AMD DRM/KFD/AMDGPU code when programming queues, memory/resource partitions, cache/QoS controls, depth-buffer state, scissor state, and render target masks. Correctness depends on exact agreement with the GPU register spec.

Important visible register groups:

- `CP_HQD_*`: compute hardware queue descriptor fields for packet queues, indirect buffers, IQ/EOP queues, dequeue/suspend state, MQD control, context save areas, GDS resource state, and queue errors.
- `TCP_WATCH[0-3]_*`: texture/cache processor watchpoint address/control fields, including `ADDR`, `MASK`, `VMID`, `MODE`, and `VALID`.
- `GDS_*`: global data share VMID base/size allocation, GWS resource assignment/reset, OA reset masks, context-switch counters/status, and memory clean status.
- `GUS_*`: arbitration, QoS, credit, latency sampling, error status, L1 channel counters, DRAM/IO priority configuration, and SDP request/control fields.
- `DB_*`, `PA_SC_*`, `CB_*`, `TA_*`, `COHER_*`: graphics pipeline state masks for depth/stencil/render control, HTILE/base addresses, scissor rectangles, clip rectangles, edge rules, target/shader masks, texture base address, and coherent destination bases.

Naming convention is consistent:  
`REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the already-shifted mask. Single-bit fields use one-bit masks; multi-bit fields expose packed ranges such as `DB_RENDER_OVERRIDE__MAX_TILES_IN_DTT_MASK` or `GUS_SDP_VCC_RESERVE0__VC*_CREDITS_MASK`.

Dependencies are purely preprocessor-level. This chunk has no includes, functions, structs, enums, or build logic visible. It depends on consumers using the macros with matching register address definitions elsewhere, likely companion `*_d.h`/offset headers not visible in this prompt.

Risks:

- Any incorrect mask/shift silently corrupts GPU register programming and can cause hangs, invalid memory accesses, rendering errors, or scheduler failures.
- Several fields are marked `UNUSED` or `RESERVED_FIELD_*`; writing nonzero values to reserved bits may be unsafe unless hardware documentation explicitly requires it.
- Many address fields are alignment-encoded, e.g. shifts of `0x2`, `0x7`, `0xc`, or names like `BASE_256B`; callers must pass addresses in the expected granularity.
- The chunk begins mid-definition (`_QUEUE_SIZE_MASK`), so nearby context and the full register name for that first macro are unavailable.

Study notes: treat this as generated hardware interface data, not hand-authored logic. When reading call sites, look for helpers that combine values as `(value << SHIFT) & MASK`, and verify that queue, VMID, GDS, DB, and scissor programming paths use the matching GC 11.0.0 register generation. Reserved/unused fields and high-address companion registers are the highest-value areas to audit for ABI correctness.
