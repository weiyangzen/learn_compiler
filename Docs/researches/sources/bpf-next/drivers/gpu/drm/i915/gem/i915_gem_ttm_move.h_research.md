# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ttm_move.h

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ttm_move.h`
Header for TTM move/copy helpers and selftest controls. It exposes move notification, failure-mode injection, GEM-to-GEM TTM copy, and post-move state adjustment hooks used by the backend and PM code. The split between public and “internal” declarations mirrors the layering in `i915_gem_ttm.c`.
