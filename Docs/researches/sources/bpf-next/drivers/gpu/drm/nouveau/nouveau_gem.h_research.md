# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_gem.h

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_gem.h`
Declares GEM-facing APIs and the `nouveau_gem_object()` cast helper. It exposes object lifecycle hooks, ioctl handlers, PRIME helpers, and `nouveau_gem_new()`.

Integration role is straightforward: shared declarations for GEM, PRIME, and ioctl registration. Dependencies are just the core Nouveau/GEM/BO headers.

Study note: this header shows the split between classic GEM ioctls (`new`, `pushbuf`, `cpu_prep`, `info`) and PRIME import/export support.
