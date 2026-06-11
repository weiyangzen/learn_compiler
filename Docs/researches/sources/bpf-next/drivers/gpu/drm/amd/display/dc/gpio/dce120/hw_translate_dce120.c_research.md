# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.c`
DCE12 translator equivalent of the DCE11 file, but register addresses are computed with `REG()` against `soc15`/`vega10` segment bases instead of legacy flat `mm*` constants. `offset_to_id` and `id_to_offset` keep the same logical coverage and the same derived-offset convention, so integration and risks are similar: DDC lookup is intentionally partial, unsupported registers return `false`, and correctness depends entirely on hardware headers matching the assumed contiguous GPIO register layout.
