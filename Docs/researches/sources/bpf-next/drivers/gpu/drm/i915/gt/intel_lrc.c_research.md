# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_lrc.c

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_lrc.c`
- Purpose: implements logical ring context image layout, state initialization, workaround batch buffers, per-context indirect batches, descriptor generation, runtime accounting, and context object allocation/pinning.
- Important symbols/configuration: `set_offsets()` plus large per-generation register offset tables; offset helpers like `lrc_ring_*`; init flow `lrc_init_state()`, `lrc_init_regs()`, `lrc_update_regs()`, `lrc_descriptor()`; state allocation `__lrc_alloc_state()/lrc_alloc()`; WA batch builders (`gen12_emit_indirect_ctx_*`, `gen8/gen9_init_indirectctx_bb`, `lrc_init_wa_ctx()`).
- Dependencies/integration: deeply tied to `intel_context`, `intel_engine_cs`, GGTT VMAs, ring buffers, default state shmem, engine workaround state, OA/RPCS, PPGTT PDP/PML4 programming, and MI command encodings. Gen12+ adds per-context/indirect BB pages and special WAs for timestamp, scratch restore, draw watermark, CCS/aux invalidation.
- Risks/study notes: this file encodes a lot of hardware ABI in register indices and batch contents; mistakes corrupt context images rather than failing cleanly. Context size/page accounting, redzone checking, and generation-specific offsets are high-value study areas.
