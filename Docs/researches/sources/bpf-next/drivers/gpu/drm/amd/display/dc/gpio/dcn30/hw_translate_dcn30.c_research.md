# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_translate_dcn30.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_translate_dcn30.c`
DCN3.0 translator for generic/HPD/GSL/DDC blocks, with no sync or I2CPAD emission. It maps DDC1..6 and VGA, generic A..G, and HPD1..6, but all GSL outputs are intentionally rejected in `id_to_offset()`. Study note: like DCN2.x, offset decoding is broader than the factory’s advertised supported logical counts, so safe usage depends on external filtering.
