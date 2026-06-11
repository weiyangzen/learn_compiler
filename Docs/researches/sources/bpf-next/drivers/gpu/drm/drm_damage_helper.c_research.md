# Research: sources/bpf-next/drivers/gpu/drm/drm_damage_helper.c

Source group: `group-001628-42c8d2416996`
Grouped report: `Docs/researches/groups/group-001628-42c8d2416996_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_damage_helper.c`
- Purpose: helpers for atomic framebuffer damage tracking and `DIRTYFB` compatibility, converting clip rectangles into plane damage blobs and providing iteration/merge utilities for drivers.
- Important symbols/configuration: `drm_atomic_helper_check_plane_damage()`, `drm_atomic_helper_dirtyfb()`, `drm_atomic_helper_damage_iter_init()`, `drm_atomic_helper_damage_iter_next()`, `drm_atomic_helper_damage_merged()`, and the internal `convert_clip_rect_to_rect()`.
- Dependencies: atomic state allocation/commit, plane mutex locking, property blobs for `fb_damage_clips`, framebuffer ownership lookup through all planes, and `drm_rect`/plane source coordinate helpers.
- Integration role: sits between userspace damage reporting and atomic plane updates. Drivers can ignore fine-grained damage and still get correct fallback behavior because helpers collapse to full-plane update when needed.
- Risks: correctness depends on locking/retry behavior and on subtle rules about when damage must be discarded, especially full modesets and source-rectangle changes. `dirtyfb` is blocking by design, so misuse can affect userspace pacing.
- Study notes: `drm_atomic_helper_damage_iter_init()` documents the semantic contract clearly: no damage blob means full update, and damage is clipped to `plane_state.src`. This file is small but important for efficient partial updates.
