# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_dmabuf.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_dmabuf.c`
Purpose: mock/live dma-buf import/export tests for self-import, cross-object import within the same driver, LMEM-only failure semantics, attachment mapping, vmap, and ownership/lifetime behavior.
Key symbols: `igt_dmabuf_export`, `igt_dmabuf_import_self`, `igt_dmabuf_import_same_driver[_lmem|_smem|_lmem_smem]`, `verify_access()` for GPU-write/native-read validation, `force_different_devices` to force non-reuse paths.
Dependencies/integration: uses PRIME hooks (`i915_gem_prime_export/import`), dma-buf attach/map/wait APIs, mock dma-bufs, memory-region-aware object creation, and GEM engine helpers for GPU writes.
Risks/study notes: same-driver import is sensitive to whether the object can remain/reach SMEM; LMEM-only import is expected to fail with `-EOPNOTSUPP`; the `if (0)` block documents intentionally untested direct imported-object mapping; `verify_access()` is the strongest end-to-end integration check here.
