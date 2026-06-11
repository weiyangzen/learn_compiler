# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/huge_pages.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/huge_pages.c`
Purpose: selftests for i915 huge-page behavior across mock and live GEM objects, PPGTT bindings, LMEM/SMEM backends, shrink paths, and 4K/64K/2M page-size selection.
Key symbols: `hugepage_ctx()` forces `vm->scrub_64K`; `huge_pages_object()` and `fake_huge_pages_object()` build real/fake objects with custom `drm_i915_gem_object_ops`; `igt_check_page_sizes()` is the main invariant checker for `sg`, `phys`, and GTT page sizes; `igt_write_huge()` and `__igt_write_huge()` validate GPU writes plus CPU readback.
Dependencies/integration: heavy use of GEM page pinning, VMA creation/pinning, runtime page-size capability masks (`RUNTIME_INFO(i915)->page_sizes`), LMEM regions, shrinker paths, and helper utilities from `igt_gem_utils` and `mock_context`.
Risks/study notes: many tests mutate object internals directly (`obj->mm.page_sizes.sg`, `obj->mm.page_mask`), so invariants depend on low-level mapping code staying consistent; Gen12.55+ PS64 behavior changes expected 64K results; shrink tests depend on swap availability and THP mount support; fake page providers model DMA/page-size metadata without backing real pages, so they target mapping logic rather than physical allocation correctness.
