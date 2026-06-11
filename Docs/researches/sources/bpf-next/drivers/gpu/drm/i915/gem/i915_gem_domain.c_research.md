# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_domain.c

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_domain.c`
- Purpose: implements GEM cache/domain transitions for CPU, WC, GTT, render, and display access, plus userspace cache/set-domain ioctls.
- Important symbols: `flush_write_domain()` is the core state machine; `i915_gem_object_set_to_{wc,gtt,cpu}_domain()` wait for GPU, pin pages, flush prior writers, then update `read_domains`, `write_domain`, `obj->mm.dirty`; `i915_gem_object_set_cache_level()` changes PAT/cache policy by marking cache dirty and unbinding all VMA; `i915_gem_object_prepare_{read,write}()` compute `CLFLUSH_BEFORE/AFTER`; `i915_gem_object_pin_to_display_plane()` forces display-safe cache policy and GGTT pinning.
- Dependencies/configuration: heavily depends on object state in `drm_i915_gem_object` (`cache_dirty`, `cache_coherent`, `pat_set_by_user`, `read_domains`, `write_domain`), page pinning, VMA iteration, frontbuffer flush/invalidate, and platform gates like `IS_DGFX`, `HAS_LLC`, `HAS_WT`, `HAS_LMEM`, `GRAPHICS_VER_FULL`.
- Integration role: this is the coherency boundary between CPU mappings/ioctls, execbuf/GPU rendering, GGTT display scanout, and backing-page acquisition; other paths rely on these helpers before direct CPU/GTT access or display pinning.
- Risks/study notes: correctness depends on subtle cache policy exceptions for user-set PAT objects and scanout buffers; mismanaging `cache_dirty` or `read/write_domain` can yield stale reads or display corruption. Study the “pat set by user” fast paths, the display-specific forced flush path, and why `prepare_read/write()` intentionally sometimes avoids immediate clflush.
