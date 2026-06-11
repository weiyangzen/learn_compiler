# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_shrinker.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_shrinker.c`
Implements reclaim integration for GEM objects: shrink lists, OOM notifier, vmap purge notifier, and per-object shrinkability state transitions. `i915_gem_shrink()` walks `purge_list` then `shrink_list`, optionally unbinding active/bound objects, calling backend `put_pages()`/`shrink()`, and accounting scanned/freed pages; helpers include `i915_gem_object_make_unshrinkable()`, `i915_gem_object_make_shrinkable()`, and purgeable variants. Dependencies are runtime PM, GT request retirement, vmap/iomap handling, swap availability, object locks, and backend shrink hooks; integration role is global memory-pressure handling across all shrinkable GEM backends. Risks are list/refcount concurrency, avoiding deadlocks during reclaim, and the distinction between “pages releasable” vs actually reclaimable system memory.
