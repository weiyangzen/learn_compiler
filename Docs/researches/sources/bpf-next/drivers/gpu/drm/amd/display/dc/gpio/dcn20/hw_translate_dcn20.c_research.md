# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_translate_dcn20.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_translate_dcn20.c`
Purpose: DCN2.0 translator for a reduced GPIO feature set. It still recognizes generic/HPD/GSL/DDC offsets in `offset_to_id`, but `id_to_offset` only supports DDC, generic, and HPD; `GPIO_ID_SYNC` is gone, `GPIO_DDC_LINE_I2C_PAD` is rejected, and every `GPIO_ID_GSL` case is marked “not implmented”. Study note: this makes translation asymmetric and leaves visible tension with factory pin counts, which set `GPIO_ID_GSL` to 0 while offset decoding still recognizes `DC_GPIO_GENLK_A`.
