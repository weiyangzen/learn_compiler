# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_gem_gtt.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_gem_gtt.c`
Purpose: large GTT/VM selftest suite for mock GGTT, live GGTT, and PPGTT paths. It stresses address-space allocation, fixed pinning, hole walking/filling, page-table growth/shrink, misalignment handling, and low-level GGTT page insertion.

Important symbols/configuration: `fake_dma_object()` builds shrinkable fake GEM objects backed by synthetic SG tables; hole exercisers (`fill_hole`, `walk_hole`, `pot_hole`, `drunk_hole`, `lowlevel_hole`) probe allocator behavior; shrink tests use `vm->fault_attr` fault injection; `misaligned_pin()` validates size/node expansion against page-size constraints; `igt_gtt_reserve()` and `igt_gtt_insert()` test `i915_gem_gtt_reserve/insert`; entry points are `i915_gem_gtt_mock_selftests()` and `i915_gem_gtt_live_selftests()`.

Dependencies/integration: tightly coupled to `i915_address_space`, `i915_vma`, `i915_ppgtt`, GGTT MM state, runtime PM, mock device/ggtt helpers, and selftest wrappers like `i915_subtests()`/`i915_live_subtests()`.

Risks: many tests deliberately push ENOMEM/ENOSPC/shrinker paths and assume cleanup is exact; fake SG construction uses huge chunks up to `BIT(31)` and could expose overflow/regression bugs; `exercise_ggtt()` explicitly restarts after manipulating `drm_mm` because hole lists may be invalidated.

Study notes: this file is the best map of i915 VM invariants: fixed-offset pinning must preserve `vma->node`, misaligned LMEM/GGTT bindings may expand VMA/node size, and page-table allocation must survive deadlock backoff (`-EDEADLK`) and shrinker interference.
