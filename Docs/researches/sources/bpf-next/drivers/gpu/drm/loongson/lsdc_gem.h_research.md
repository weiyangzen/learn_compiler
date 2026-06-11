# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_gem.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_gem.h`
Purpose: declaration header for GEM/PRIME entrypoints and debug helpers. Key exported APIs are `lsdc_prime_import_sg_table`, `lsdc_dumb_create`, `lsdc_gem_init`, `lsdc_show_buffer_object`, and `lsdc_gem_object_create`. Integration role: this is the boundary between core DRM ioctls / fb helpers and the TTM-backed BO implementation.
