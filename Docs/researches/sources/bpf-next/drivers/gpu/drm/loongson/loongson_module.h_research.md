# Research: sources/bpf-next/drivers/gpu/drm/loongson/loongson_module.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/loongson_module.h`
Purpose: tiny shared header exposing the module-global `loongson_vblank` flag and the PCI driver object. Integration role: it lets the main driver use module policy without duplicating declarations. Study note: this is purely linkage-facing.
