# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_client_blt.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_client_blt.c`
Purpose: validates client BLT copy behavior across linear/X/Y-tiled buffers, including fast-blit vs legacy BLT commands, swizzling, and relocation of buffers within the GTT.
Key symbols: `linear_x_y_to_ftiled_pos()` models XeHP+ Tile4/F layout; `prepare_blit()` emits either `GEN9_XY_FAST_COPY_BLT_CMD` or `XY_SRC_COPY_BLT_CMD`; `tiled_offset()` computes expected CPU-visible layout; `verify_buffer()` checks data landed at the expected tiled offset.
Dependencies/integration: uses BLT engine MMIO programming, batch construction in mapped internal objects, `intel_context_create_request()`, `emit_bb_start()`, `igt_vma_move_to_active_unlocked()`, and random engine/buffer placement.
Risks/study notes: correctness hinges on manually encoded tiling/swizzle formulas matching hardware generations; `fastblit_supports_x_tiling()` gates a subtle display-dependent Xe path; failures can come from addressing, swizzle, relocation, or engine execution, so `verify_buffer()` plus logged tiling mode are the main debugging anchors.
