# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_translate_dcn21.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_translate_dcn21.c`
Renoir translator reflecting the reduced port set: `offset_to_id()` supports HPD 1..6, GSL, DDC1..5, and VGA, but no DDC6, no I2CPAD, and no sync. `id_to_offset()` likewise uses `DC_GPIO_DDC5_*` masks as the template and rejects GSL emission entirely. Integration is standard through `funcs`; the main study point is that this file deliberately narrows the valid GPIO universe relative to older DCN code, so callers must align enums with the ASIC’s real port inventory.
