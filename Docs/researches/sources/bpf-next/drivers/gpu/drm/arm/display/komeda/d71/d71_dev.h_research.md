# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_dev.h

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_dev.h`
- Purpose: D71 private device/pipeline structure definitions and chip-level function declarations.
- Important symbols/configuration: `struct d71_pipeline`, `struct d71_dev`, `to_d71_pipeline`, declarations for `d71_probe_block`, `d71_read_block_header`, `d71_dump`, `d71_pipeline_funcs`.
- Dependencies/integration: bridges generic Komeda objects with D71-private register block pointers like `lpu_addr`, `cu_addr`, `dou_addr`.
- Risks/study notes: mostly structural glue; the key thing to track is which register block pointers are populated during enumeration and later assumed non-null in IRQ/update paths.
