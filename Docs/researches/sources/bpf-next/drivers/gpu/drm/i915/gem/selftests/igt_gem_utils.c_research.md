# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/igt_gem_utils.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/igt_gem_utils.c`
Purpose: shared selftest helpers for allocating requests from a GEM context and generating GPU store-dword batches.
Key symbols: `igt_request_alloc()` resolves/pins an engine context then creates a request; `igt_emit_store_dw()` builds an internal batch object encoding repeated store-dword commands; `igt_gpu_fill_dw()` submits that batch against a target VMA and marks batch/target active.
Dependencies/integration: depends on request creation, VMA pinning, engine `emit_bb_start`, chipset flush, and generation-specific MI command encodings.
Risks/study notes: helper assumes caller already pinned target VMA for `igt_gpu_fill_dw()`; address encoding changes at gen4/gen8 boundaries are explicit here, so many higher-level tests transitively rely on this file for correct GPU write behavior.
