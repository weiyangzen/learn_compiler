# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_mmio_gem.h

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mmio_gem.h`
- Purpose: minimal API for creating, querying, and destroying MMIO-backed GEM wrappers.
- Important symbols/configuration: `xe_mmio_gem_create()`, `xe_mmio_gem_mmap_offset()`, `xe_mmio_gem_destroy()`.
- Dependencies/integration/risks: intentionally opaque; callers must manage lifecycle and hand the fake offset to userspace correctly.
