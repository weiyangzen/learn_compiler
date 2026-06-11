# Research: sources/bpf-next/drivers/gpu/drm/vc4/Makefile

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/Makefile`
- Purpose: build manifest for core VC4 driver objects and optional KUnit/debugfs pieces.
- Important symbols/configuration: `vc4-y` core object list, conditional `vc4-$(CONFIG_DRM_VC4_KUNIT_TEST)` test objects, `vc4-$(CONFIG_DEBUG_FS) += vc4_debugfs.o`, `obj-$(CONFIG_DRM_VC4) += vc4.o`.
- Dependencies/configuration: exposes that test code is linked into the same module when enabled.
- Integration role: build-time composition of VC4 display/rendering code plus test helpers.
- Risks: none in logic; useful for locating where test scaffolding enters the module.
- Study notes: object list is explicitly kept sorted.
