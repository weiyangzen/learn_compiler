# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_hwdb.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_hwdb.c`
- Purpose: small hardware database mapping chip identity tuples to supported display count and framebuffer format tables.
- Important symbols: `vs_formats_array_no_yuv444`, `vs_formats_array_with_yuv444`, `vs_chip_identities[]`, and `vs_fill_chip_identity()`.
- Dependencies/integration: reads top-level chip registers through regmap and selects one of several hardcoded identity entries; the chosen `formats` list feeds plane initialization.
- Risks/study notes: the two visible format arrays are currently identical despite the names, so YUV444 capability differentiation is not implemented yet. Matching allows wildcard customer IDs via `~0U`, making entry order significant.
