# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_gem.h

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_gem.h`
Header for Armada GEM object layout and exported helpers. `struct armada_gem_object` tracks CPU mapping, physical/device addresses, backing type (`linear`, `page`, or imported `sgt`), and an optional live-update callback used by cursor writes. Study note: understanding these fields is necessary to follow how scanout, fbdev, cursor upload, and PRIME import all share the same object type.
