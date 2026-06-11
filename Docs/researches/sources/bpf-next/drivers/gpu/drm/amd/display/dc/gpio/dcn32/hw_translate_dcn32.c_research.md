# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`
DCN3.2 translator reflecting the same reduced topology as the factory: generic A..F, HPD1..5, GSL recognition, and DDC1..5 plus VGA. `id_to_offset()` rejects GSL, sync, and I2CPAD, and its DDC masks are based on `DC_GPIO_DDC1_*` rather than a highest-numbered port template. Study note: this file matches the factory’s five-port DDC idea better than older DCN variants, but generic logical count still exceeds the number of concrete mux register descriptors.
