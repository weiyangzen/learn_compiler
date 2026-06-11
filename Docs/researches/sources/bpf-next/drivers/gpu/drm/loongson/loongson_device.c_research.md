# Research: sources/bpf-next/drivers/gpu/drm/loongson/loongson_device.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/loongson_device.c`
Purpose: static chip-description table for supported Loongson graphics/display variants. Important symbols are the two `lsdc_kms_funcs` tables, the `loongson_gfx_desc` instances for LS7A1000 and LS7A2000, and `lsdc_device_probe()`, which maps PCI ID-derived chip IDs to descriptor records. Integration role: this is the dispatch layer that selects per-chip limits and function tables before the generic DRM probe path runs.
